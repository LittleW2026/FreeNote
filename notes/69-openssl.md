# #69 openssl/openssl —— 已完成（2026-12-12 补跑计入，中量档第六个）

- **状态**：2026-12-12 分析完成但验证被执行风险检查拦住未计入；同日 统一批准 21 个补跑项目都跑后补跑通过，**计入完成数**。进度 91/100 → **92/100**，未计入清单 9 → 8 个。
- **实测结果**（详见下方「补跑实测」）：out-of-source 构建 `make -j1` 一次成功（约 13 分钟），安装到 `~/tmp-build/openssl-install`；自写验证 **49/49 全过、两次一致**；上游精选 17 个配方中 **14 个全过**（evp/x509/rsa/ec/ecdsa/bn/rand/provider/mac/kdf/asn1_encode/asn1_decode/sslapi/dtls），3 个因沙箱禁 UDP 环境失败（quicapi 的 `dgram_sendmmsg: Operation not permitted`、tls13messages 与 tls13psk 的 DTLS 场景 s_client 挂死超时），FIPS 按计划跳过。
- **版本**：master，commit `5b9a9e092662229d4468c26c217d678eb641bd95`（2026-12-11），即 **OpenSSL 4.2-dev**（NEWS.md 顶节 "OpenSSL 4.2 [under development]"；Configure 的版本表已列到 `[4, 2]`）。Apache-2.0，Star 31,689。
- **定位**：互联网加密的事实标准实现——TLS/DTLS/QUIC 三协议 + 全强度通用密码库 + FIPS 合规模块 + 命令行瑞士军刀。curl、git、nginx、mosquitto、valkey、Python、Node……几乎所有联网软件的 TLS 都落在这一个库上。

## 一句话理解

OpenSSL = **libcrypto（算法）+ libssl（协议）+ openssl CLI（工具）**，3.0 之后的核心重构是 **Provider 架构**：算法不再是写死的函数表，而是按名字从 provider 里 fetch 出来的可插拔实现；libssl 只管协议状态机，密码运算全部下沉到 EVP + provider。

## 理解总结

### 1. 三件套与规模

- `libcrypto`：通用密码库（摘要、对称/非对称密码、KDF、MAC、随机数、BN 大数、EC、ASN.1/DER、X.509、PKCS#12/CMS/CMP、OCSP、TS）。
- `libssl`：TLS ≤ 1.3（RFC 8446）、DTLS ≤ 1.3（RFC 9147）、QUIC v1（RFC 9000，客户端自 3.2、服务端自 3.5）。
- `openssl` CLI：`apps/` 下约 50 个子命令（`s_client`/`s_server`、`req`、`x509`、`dgst`、`enc`、`genpkey`、`pkcs12`、`cms`、`ocsp`……），`progs.pl` 做分发表。
- 规模（实测数）：全仓 `.c` 文件 1,706 个（含 `test/`）、公开头文件约 525 个、`doc/man*` 共 930 篇（man3 688 篇、man1 63 篇）、`test/` 下 298 个测试 C 文件 + 417 个测试配方（`.t`）。

### 2. Provider 架构（3.0 的核心重构，理解 OpenSSL 的钥匙）

- **OSSL_LIB_CTX**：库上下文，一切 fetch 都挂在它上面；`NULL` = 默认上下文。多上下文 = 多套配置互不干扰（`crypto/context.c`）。
- **fetch**：`EVP_MD_fetch(ctx, "SHA256", "provider=default")` 这类调用按名字 + 属性查询（properties，如 `provider=`、`fips=yes`）去 provider 里找实现。`crypto/evp/evp_fetch.c` + `crypto/core_fetch.c` + `crypto/core_namemap.c`（名字→数字 id 的映射表）。
- **OSSL_DISPATCH / OSSL_ALGORITHM**（`include/openssl/core_dispatch.h`、`core.h`）：provider 向核心交一张函数指针表（以 0 结尾），核心按函数 id（如 `OSSL_FUNC_digest_init`）取用；`OSSL_ALGORITHM` 是算法名 + 属性 + 实现表。算法与调用方之间只有这张表，没有直接函数调用——这就是第三方 provider 能动态插进来的原因。
- **五大内置 provider**（见 `README-PROVIDERS.md`）：
 - `default`：全部标准实现，内建进 libcrypto，首次取算法时自动加载；
 - `legacy`：MD2/MD4/RC4/DES/Blowfish/IDEA/SEED 等老算法，默认不加载，升级后找不到算法多半是缺它；
 - `fips`：FIPS 140 合规子集，独立 `fips.so`，须 `enable-fips` 才编、不自动装，加载时跑自测（KAT）；
 - `base`：只含编解码等非密码算法，配 FIPS 用；
 - `null`：什么都不含，专门用来阻止 default 自动加载。
- **EVP 层**：`EVP_MD`/`EVP_CIPHER`/`EVP_PKEY`/`EVP_MAC`/`EVP_KDF` 是统一门面，背后全是 fetch 出来的 provider 实现；老式的 `EVP_sha256()` 这类函数只是返回内建方法的快捷方式。`demos/digest/EVP_MD_demo.c` 是官方推荐写法：`OSSL_LIB_CTX_new()` → `EVP_MD_fetch()` → `EVP_DigestInit/Update/Final`。

### 3. libssl：状态机 + 记录层 + 密钥编排

- **状态机**（`ssl/statem/`）：`statem.c` 是总调度，`statem_clnt.c` / `statem_srvr.c` 是客户端/服务端两张状态表，`statem_dtls.c` 处理 DTLS 的重传与 epoch；TLS 1.3 的状态比 1.2 少一轮（ServerHello 后直接加密，0-RTT/PSK 提前恢复会话）。
- **记录层**（`ssl/record/`）：`rec_layer_s3.c` 是 TLS 记录层（分片、加密、MAC、序号防重放），`rec_layer_d1.c` 是 DTLS（加 epoch + 显式序号 + 重传缓冲）；`record/methods/` 里有 `tls13_meth`、`tls1_meth`、`dtls_meth`，还有 **`ktls_meth`——内核 TLS（kTLS）卸载**，把记录层加密交给内核。
- **密钥编排**（`ssl/tls13_enc.c`、`s3_enc.c`、`t1_lib.c`）：TLS 1.3 的 HKDF 密钥表（early secret → handshake secret → master secret → 应用密钥），`ssl_ciph.c` 做密码套件协商，`ssl_cert.c` 做证书链验证，`ssl_sess.c` 做会话恢复（ticket/PSK）。
- **QUIC**（`ssl/quic/`，约 50 个文件）：独立子系统——`quic_channel.c`（连接）、`quic_txp.c`/`quic_rx_depack.c`（发送/接收解包）、`quic_ackm.c`（ACK 管理）、`quic_fc.c`（流控）、`quic_tls.c`（QUIC 的 TLS 握手复用 libssl 的 TLS 1.3 密钥编排）、`quic_thread_assist.c`（辅助线程做定时器/重传）。另有 `demos/guide/quic-*.c` 与 `demos/http3/`（nghttp3 演示）。

### 4. 密码学核心（crypto/ 下约 164 个子目录）

- **BN**（`crypto/bn/`）：任意精度整数，Montgomery 乘法（`bn_mont.c`）是 RSA/ECDSA 的速度与恒定时间根基；`bn_prime.c` 做素性测试。
- **EC**（`crypto/ec/`）：NIST 曲线 + X25519/X448 + Ed25519/Ed448，标量乘法走恒定时间梯子（4.x 刚修过通用曲线标量乘法的时序侧信道，见 NEWS 4.0.3 CVE-2026-54872）。
- **对称密码**（`providers/implementations/ciphers/`）：AES 有按平台分的硬件实现（`cipher_aes_hw_aesni.c`、`cipher_aes_hw_armv8.c`、`cipher_aes_hw_s390x.c`、RISC-V 等）+ AES-GCM/CCM/SIV/OCB；ChaCha20-Poly1305、ARIA、Camellia、SM4（国密）都在。
- **摘要/KDF/MAC**：SHA-1/2/3、SHAKE、BLAKE2、SM3；HKDF/PBKDF2/scrypt/Argon2（`demos/kdf/` 有示例）；HMAC/CMAC。
- **后量子**（4.x 的重点）：ML-KEM（Kyber）、ML-DSA（Dilithium）、SLH-DSA；TLS 里已有杂交密钥交换组 `MLKEM1024X448`（4.2 新更名，原名 `X448MLKEM1024`）。
- **X.509/ASN.1**（`crypto/x509/`、`crypto/asn1/`）：证书解析、链验证、CRL/OCSP、CMP/CRMF（证书管理协议）。
- **FIPS 自测**（`providers/fips/`）：`fipsprov.c` + `self_test.c` + `self_test_kats.c`——模块加载时先跑已知答案测试（KAT），不过就拒绝提供服务；这是 FIPS 140 的硬性要求。

### 5. 构建系统：Configure 是 Perl 程序

- `./Configure` 本身就是 Perl 脚本（`Configure` 约几千行），读 `Configurations/*.conf` 里的目标表（`10-main.conf` 等），按平台生成 Makefile / ninja 文件；`build.info` 文件是各目录的构建清单（源文件、依赖、生成规则），`configdata.pm` 是生成的配置数据。
- 支持 out-of-source 构建（在别的目录跑 `perl <srcdir>/Configure`），`--prefix` 定安装位置；`no-asm` 关汇编优化、`enable-fips` 编 FIPS 模块、`no-shared` 编静态库。
- 版本号不在代码里写死：`include/openssl/opensslv.h.in` 是模板，Configure 按 `major/minor/patch/prerelease` 生成真正的 `opensslv.h`（所以源码树里没有 `opensslv.h`，只有 `.in`）。

### 6. 测试体系：417 个配方 + 自研 harness

- `test/recipes/` 下 417 个 `.t` 测试配方，按编号分组：`01-` 基础健全性、`04-` ASN.1/provider、`10-` BN、`15-` EC/RSA、`20-` KDF/MAC、`25-` X509、`30-` EVP/密码、`70-` TLS 1.3/DTLS 1.3/QUIC、`80-` SSL 新接口、`90-` 杂项；`test/testutil/` 是测试框架（driver、输出比对、provider 加载辅助）。
- `make test` 跑 `test/run_tests.pl`，支持 `TESTS="test_evp test_digest ..."` 只跑指定配方、`HARNESS_JOBS` 并行。
- 另有 `test/fuzz/`（libFuzzer 目标）、ACVP 测试（`acvp_test.c`，NIST 密码算法验证向量）。

### 7. 4.x 线的变化（NEWS.md / CHANGES.md）

- **4.0**：QUIC 服务端、DTLS 1.3 基础、后量子算法进默认 provider；安全修复节奏加快（4.0.3 修了 10 个 CVE，含 QUIC 放大攻击、O(n²) 分片重组 DoS、SM2 非恒定时间标量乘法）。
- **4.1**：DTLS 1.3 正式支持、RFC 8701 GREASE、DTLS 的 SSL listener API、IKEv2 KDF、ppc64le/x86_64 的 ML-DSA/ML-KEM NTT 优化、AVX-512 SHAKE。
- **4.2（开发中）**：TurboSHAKE / KangarooTwelve（RFC 9861）、Java keytool PKCS#12 对称密钥支持、TLS 派生多个 `EVP_SKEY`、ML-KEM-1024+X448 杂交组正式定名 `MLKEM1024X448`、RFC 7250 原始公钥（RPK）的 s_client/s_server 支持。

### 8. 对照

- vs **#16 curl**：curl 是 TLS 的*使用者*，OpenSSL 是 TLS 的*实现者*；curl 的 `lib/vtls/openssl.c` 就是对 libssl 的一层薄封装，理解 OpenSSL 才能理解 curl 的 TLS 行为（证书验证、ALPN、会话恢复）。
- vs **#64 git**：git 只用 OpenSSL 的一小部分（历史上主要是 SHA-1/MD5 摘要与 zlib 之外的哈希），且正在往自带 SHA-256 实现走——OpenSSL 之于 git 是“顺手用的工具箱”，之于 curl 是“核心依赖”。
- vs **#57 valkey / #54 mosquitto**：两者都在自己的事件循环上挂 OpenSSL 做 TLS；mosquitto 的 TLS 是可选编译项，OpenSSL 是它们的“加密外包商”。
- vs **#68 llama.cpp**：无直接关系，但都是“一个 C/C++ 库就是一个生态”的例子；llama.cpp 用 ggml 张量做推理，OpenSSL 用 provider 做算法分发——都是“核心抽象 + 可插拔后端”。

## 自写验证：49 项，补跑实测 49/49 全过（两次一致）

文件：`69-openssl/test_openssl_verify.c`（675 行，纯 C，`CHECK` 宏计数）。

分组与数量（写的时候数过，`grep -c CHECK` 扣掉宏定义是 49 项）：

| 组 | 项数 | 内容 |
| --- | --- | --- |
| 版本 | 3 | major==4、minor==2、版本字符串 "OpenSSL 4.2" 开头 |
| 摘要 | 7 | SHA-256/SHA-512/SHA3-256/SHA-1/MD5("abc") 已知答案；`provider=default` 取 SHA256 成功；MD2 取不到（legacy-only） |
| MAC/KDF | 2 | HMAC-SHA256 RFC 4231 用例 2；HKDF-SHA256 RFC 5869 用例 1（OKM 42 字节） |
| 对称密码 | 4 | AES-128-CBC、AES-256-CBC 已知答案；AES-128-GCM 往返；篡改密文后标签校验失败 |
| RSA-2048 | 7 | 生成；PKCS#1 v1.5 签名/验签/篡改失败；PSS 签名/验签；OAEP 加解密往返 |
| EC/X25519/Ed25519 | 9 | P-256 生成×2；ECDSA 签名/验签；ECDH 两边密钥一致；X25519 生成×2、共享密钥一致；Ed25519 生成/签名/验签 |
| X.509 + TLS 1.3 | 11 | 自签名证书生成/验签/v3/自签；BIO 对上握手完成；协商 TLS 1.3；密码套件非空；客户端看到对端证书；双向传 "ping"/"pong" |
| BN/RAND/Provider | 6 | 2^10 mod 1000 = 24；2^63+2^63 = 2^64；RAND_bytes 成功且两次不同；加载 default provider；新 libctx 里取 SHA256 |

已知答案的验证手段（全部独立于仓库，不是从文档抄的）：
- 摘要/HMAC/HKDF：python3 `hashlib`/`hmac` 实测算过；
- AES-128-CBC（NIST SP 800-38A F.2.1）：系统 openssl 3.0.13 命令行实测吻合；
- AES-256-CBC（NIST SP 800-38A F.2.5）：密钥 `603deb10...14dff4`、IV `000102...0f`、明文 `6bc1bee2...172a`，密文 `f58c4c04d6e5f1ba779eabfb5f7bfbd6`，系统 openssl 3.0.13 实测吻合。**分析阶段曾把密钥尾抄错成 `...097f0b` 且少一个字节、期望值跟着写成 `f07a52bb...`，还误注「f58c 是另一组参数的向量」——补跑实测时发现并改正；对错密钥 4.2-dev 与 3.0.13 算出同一结果（`82bf63e3...`），库本身没问题，错的是我的向量。**
- AES-128-GCM：`openssl enc` 不支持 AEAD 模式，无独立验证手段，只做往返 + 篡改检测，不写固定向量（NIST 零向量可留到补跑时加）。

写程序时修过的三个坑（已改进文件，补跑时不用再踩）：
1. `EVP_DigestSignFinal` / `EVP_DigestSign` 要求调用前 `*siglen` 已是缓冲区大小，`siglen = 0` 会直接失败；
2. `strncmp(version, "OpenSSL 4.2", 12)` 会把第 12 个字符 `\0` 拿去跟 `.` 比，必须用 11；
3. `SSL_get_peer_certificate` 返回的证书要自己 `X509_free`，别直接嵌在 CHECK 里。

补跑实测时又发现并修了初版的三个 bug（全是我的测试写错，库没问题）：
4. `BIO_new_bio_pair(&cbio, &sbio, 0, 0)` 参数顺序写反——正确签名是 `(BIO **bio1, size_t writebuf1, BIO **bio2, size_t writebuf2)`，初版把 `&sbio` 当缓冲区大小、把 0 当 bio2 指针，直接段错误；
5. `BN_copy(y, x) == 1` 误判——`BN_copy` 返回 `BIGNUM *`，应判 `!= NULL`；
6. AES-256 密钥尾抄错（见上）。另：4.x 起 `X509_get_subject_name` 返回 `const X509_NAME *`，往自建证书里加条目须显式去掉 const。

## 补跑实测（2026-12-12）

- **构建**：`perl Configure --prefix=~/tmp-build/openssl-install --openssldir=.../ssl`（target linux-x86_64）+ `make -j1`，约 13 分钟一次成功，0 警告；`make install` 成功。安装版 `openssl version` 报 `OpenSSL 4.2.0-dev`；默认不写 rpath，跑安装版二进制须设 `LD_LIBRARY_PATH=~/tmp-build/openssl-install/lib64`。
- **自写验证**：修掉上面 4–6 三个 bug 后 **49/49 全过、两次一致、零警告**。含 BIO 对上真实 TLS 1.3 握手 + 双向数据、X.509 自签名生成/验签、RSA/EC/X25519/Ed25519、provider fetch 与 MD2 取不到（legacy-only，实测证实）。
- **上游精选配方**（`HARNESS_JOBS=1`，清代理变量；共 417 个配方，只跑 17 个）：
 - **14 个全过**：`test_asn1_decode`、`test_asn1_encode`、`test_provider`、`test_rand`、`test_bn`、`test_ec`、`test_ecdsa`、`test_rsa`、`test_kdf`、`test_mac`、`test_x509`、`test_evp`（37 秒，最重）、`test_sslapi`、`test_dtls`（API 级 DTLS 用内存 BIO，不碰 UDP，所以能过）。
 - **3 个环境失败（沙箱禁 UDP，与预期一致）**：`test_quicapi` 明确报 `dgram_sendmmsg: Operation not permitted`；`test_tls13messages` 与 `test_tls13psk` 里的 DTLS 场景 spawn `s_client -dtls` 连 `[::1]` 后挂死（UDP 包发不出去、s_client 又无有效超时），前者手动终止、后者 240 秒超时终止。归环境原因，非库 bug。
 - `00-prep_fipsmodule_cnf` 跳过（非 FIPS 构建），符合计划。
 - 注：补跑清单里写的 `test_digest`/`test_cipher`/`test_asn1` 三个配方名不存在（摘要/密码覆盖在 `test_evp` 里，ASN.1 拆成 encode/decode/parse 等），已按实际配方名调整。

## 诚实缺口

- 上游 417 个配方只跑了 17 个精选；`test_tls13messages`/`test_tls13psk` 的 TLS 场景部分被同配方内的 DTLS 场景挂死拖住，未单独跑完（TLS 1.3 本身已由自写验证的 BIO 对握手 + `test_sslapi` 覆盖）。
- 没测真实网络 TLS（沙箱无外网，且 `s_client` 连真实服务器本就超出范围验证）。
- 没测 FIPS provider（须 `enable-fips` + `fipsinstall`，且合规版本另有要求；按计划跳过）。
- 没测 QUIC 真实握手（沙箱禁 UDP，`test_quicapi` 在发包处被 EPERM 拦下）。
- 没测 kTLS、硬件加速路径的正确性差异（AES-NI 等汇编已编入并参与了全部测试，但没做 no-asm 对照）、多线程 `OSSL_LIB_CTX` 隔离、后量子算法（ML-KEM/ML-DSA 只做了分析，未实测）。

## 补跑清单（已执行完毕，2026-12-12）

原清单 7 条已全部执行：out-of-source 构建 + 安装、自写 49 项、上游精选配方、UDP 环境分类、FIPS 跳过、克隆未改动、台账计入。结果见上方「补跑实测」。构建目录 `~/tmp-build/openssl-build`、安装目录 `~/tmp-build/openssl-install` 保留备查。
