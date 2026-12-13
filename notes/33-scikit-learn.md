# #33 scikit-learn/scikit-learn

- **仓库**：https://github.com/scikit-learn/scikit-learn
- **版本**：main 分支 `1.11.dev0`，commit `ae2235c`（2026-12-10）
- **许可证**：BSD-3-Clause（`COPYING`）
- **Star**：68,545（队列核实值；动手时未重核）
- **语言**：Python + Cython（676 个 `.py` 文件约 392,143 行 + 52 个 `.pyx` 文件）
- **依赖**：numpy ≥ 1.26.3、scipy ≥ 1.12.0、joblib、narwhals、threadpoolctl；Python ≥ 3.12
- **定位**：Python 机器学习的事实标准库——统一的估计器 API 之上，挂了 200+ 个经典算法。

## 一句话理解

scikit-learn 不是“一堆算法的合集”，而是一套**“契约 + 注册表 + 流水线”的机器学习操作系统**：`BaseEstimator` 用 `__init__` 签名内省定义参数契约，`fit/predict/transform` 是所有估计器共享的动词，`Pipeline` 把若干估计器串成一条可整体调参的流水线，`GridSearchCV`/`cross_validate` 把“切分—训练—评分”做成可并行、可复用的评估原语；重活（树分裂、k-means、距离计算、梯度提升）全部下沉到 Cython，Python 层只做分发与拼装。

## 核心理解

### 1. 估计器契约（`sklearn/base.py`，1,407 行）

- **`BaseEstimator`**：所有估计器的基类。`__init__` 必须把全部超参数写成显式关键字参数（不许 `*args/**kwargs`），因为 `get_params` 靠 `inspect.signature(__init__)` 内省出参数名（`_get_param_names`，base.py:220）。
- **`get_params(deep=True)` / `set_params(**params)`**：参数是字典；嵌套估计器的参数用 `step__param` 双下划线寻址——这是 Pipeline、GridSearchCV 能整体调参的根基。
- **拟合属性以下划线结尾**：`coef_`、`classes_`、`mean_` 等只在 `fit` 后出现；`check_is_fitted` 靠“有没有带下划线的属性”判断是否已拟合，未拟合调用 `predict` 抛 `NotFittedError`。
- **`clone(estimator)`**：深拷贝参数、不拷贝已拟合的数据，返回一个未拟合的同参数估计器；GridSearchCV 每个候选/每折都先 clone 再 fit，避免状态泄漏。
- **Mixin 决定“是什么”**：`ClassifierMixin` / `RegressorMixin` / `TransformerMixin` / `ClusterMixin` / `OutlierMixin` / `DensityMixin` 只加少量方法（`TransformerMixin.fit_transform` 就是 `fit` 后 `transform`；`ClassifierMixin.score` 是准确率），类型由 mixin + `__sklearn_tags__` 声明，不是靠继承层级硬编码。
- **Tags（`sklearn/utils/_tags.py`）**：`Tags`/`ClassifierTags`/`RegressorTags`/`TransformerTags`/`TargetTags` 描述估计器的能力（能处理多分类？能处理 NaN？需要 y？输入什么类型？），`check_estimator` 靠 tags 决定跑哪些通用检查。
- **`_fit_context` 装饰器**（base.py:1356）：每个 `fit` 入口先 `_validate_params()`（按类上声明的 `_parameter_constraints` 校验超参数取值），再进 `config_context(skip_parameter_validation=...)`，避免嵌套调用时重复校验——参数校验只在公共 API 边界做一次。

### 2. 数据校验（`sklearn/utils/validation.py`）

- **`validate_data(self, X, y)` / `check_array` / `check_X_y`**：统一入口——转 ndarray、定 dtype、禁 NaN/inf（除非允许）、记 `n_features_in_` 与 `feature_names_in_`；`predict` 侧用 `reset=False` 复核特征数一致。这是“垃圾进、报错出”的第一道防线，也是自写估计器必须走的路（见下面的实测边角）。
- **`column_or_1d`**：把列向量 y 压成 1 维，压不成就报 `DataConversionWarning`。

### 3. Pipeline（`sklearn/pipeline.py`，2,402 行）

- **结构**：`steps` 是 `(name, estimator)` 列表；除最后一步外都必须是 transformer（有 `transform`），最后一步可以是任意估计器；`_validate_steps` 在 fit 时检查。
- **`_fit`**：依次对每步调 `_fit_transform_one`（fit 后 transform，输出喂给下一步）；`memory` 参数给 joblib 缓存，transformer 的 fit 结果按输入哈希缓存，调参时可跳过未变的预处理步。
- **参数路由**：`set_params(clf__C=...)` 靠 `get_params` 的双下划线寻址；`fit` 的 `**params` 按 `step__param` 分发给各步。`Pipeline` 本身也是估计器，所以 GridSearchCV 可以直接搜 `pipe__C`。
- **`FeatureUnion` / `ColumnTransformer`**：同一份 X 的多路并行变换（`_fit_transform_one` 并行跑各分支再 `hstack`）；`ColumnTransformer` 按列下标分派不同 transformer，是处理数值+类别混合数据的标准写法。

### 4. 模型选择与评估（`sklearn/model_selection/`）

- **切分器是对象**：`KFold` / `StratifiedKFold` / `GroupKFold` / `TimeSeriesSplit` / `ShuffleSplit` 都实现 `split(X, y, groups)` 生成器，返回训练/测试下标；`check_cv` 把整数、`"auto"`、切分器统一成切分器对象。`StratifiedKFold` 按 y 的类别比例分层，保证每折类别分布一致。
- **`cross_validate` / `cross_val_score`**：核心原语是 `_fit_and_score`（`_validation.py:654`）——clone 估计器、在训练折上 fit、在测试折上 score，返回分数、拟合时间、评分时间；`cross_val_score` 是只取分数的薄壳。并行靠 joblib `Parallel`。
- **`GridSearchCV.fit`**（`_search.py:966`）：先 `check_cv`、再 `clone(self.estimator)`，`_run_search` 枚举 `ParameterGrid(param_grid)` 的笛卡尔积，`evaluate_candidates` 对每个候选跑全部折；`_select_best_index` 按 `refit` 指定的度量挑最优参数；`refit=True` 时在全量数据上重训最优估计器，`best_estimator_`、`best_params_`、`cv_results_`（每候选每折的分数/时间表）是它的三件套输出。`RandomizedSearchCV` 只把枚举换成按分布采样。
- **Scorer（`sklearn/metrics/_scorer.py`）**：`make_scorer` 把“y_true, y_pred → 分数”的函数包成 scorer 对象；`_BaseScorer` 负责按 `response_method`（predict / predict_proba / decision_function）取预测值；多度量时用 `_MultimetricScorer`。`check_scoring` 按估计器类型（分类/回归/聚类）选默认度量（分类默认 accuracy，回归默认 R²）。

### 5. 算法层：Python 薄壳 + Cython 核心

- **LogisticRegression**（`linear_model/_logistic.py`，2,890 行）：`fit` 先 `_validate_data`，再按 solver 分发——`lbfgs`（scipy）、`newton-cg`、`saga`（随机平均梯度，支持 elasticnet）、`liblinear`（已弃用，1.12 移除）；`_check_solver` 在 `solver="auto"` 时按数据规模/稀疏性自动选（稠密小数据 → `lbfgs`，大数据 → `newton-cd` / `newton-cd-gram`）。
- **本版实测发现的 API 变化**：`C` 参数在 1.10 已弃用、1.14 将移除，改用 `alpha`（`alpha = 1/C`）；`get_params()["C"]` 现在返回哨兵 `"deprecated"`。默认 `solver="auto"`，不再是 `"lbfgs"`。
- **随机森林**（`ensemble/_forest.py`，3,080 行）：`BaseForest.fit` 做校验 → `_validate_y_class_weight` → 按 `bootstrap` 决定每棵树的采样下标（`_generate_sample_indices`），`_parallel_build_trees` 用 joblib 线程后端并行建树（Cython 建树时释放 GIL，所以线程比进程划算）；`warm_start` 允许追加树而不重训。
- **KMeans**：Lloyd 与 Elkan 两种实现都在 Cython（`_k_means_lloyd.pyx` / `_k_means_elkan.pyx`），`score` 返回 `-inertia_`。
- **52 个 `.pyx` 文件**：树分裂、k-means、DBSCAN 内循环、直方图梯度提升、距离计算、NMF、LDA 等全部是 Cython；Python 层只负责参数、校验与调度。

### 6. 与 NumPy / pandas 的分工

- **NumPy（#31）**：提供 ndarray 与 ufunc——scikit-learn 的 X/y 本质上就是 ndarray，`check_array` 保证输入是数值型 ndarray；但 NumPy 没有“模型”的概念。
- **pandas（#32）**：提供带标签的表格与 IO——scikit-learn 接受 DataFrame 输入（`set_output("pandas")` 可让 transform 输出 DataFrame），但内部一律转 ndarray 计算；它不做表格操作，只做“X, y → 模型”。
- **三层分工**：NumPy 管“数怎么算得快”，pandas 管“表怎么组织得对”，scikit-learn 管“模型怎么训得对、选得好”。自研下载器要做速率统计、任务分类、异常检测时，直接复用这套分工即可。

### 7. 对纯软件方向的价值

- **统一 API 是最大的资产**：任何模型都只有 `fit/predict` 两个动词，换模型只换一行——自研工具要加“规则脚本 / 分类器 / 异常检测”时，照抄这套契约，调用方不用改。
- **Pipeline + GridSearchCV 是可照抄的清单**：预处理与模型串成一条可整体调参的流水线、超参搜索用“clone + 切分 + 并行评分”的固定套路、评分结果记成一张表——这三件套直接对应下载器的“任务定义 → 调度 → 评估”循环。
- **校验只在边界做一次**：`_fit_context` + `validate_data` 的模式（公共入口校验、内部调用跳过）值得学，避免每层都重复校验拖慢热路径。
- **`check_estimator` 是免费的契约测试**：自写估计器只要通过它，就保证了与 Pipeline、GridSearchCV、clone 的互操作——相当于给自研工具的插件接口配了一套合规测试。

## 测试结果（全部实测，全过）

### 自写验证：62 项，0 失败

`33-scikit-learn/test_sklearn_verify.py`（约 4 秒，本地数据，零联网），13 组：

| 组 | 内容 |
| --- | --- |
| 数据集 | load_iris / load_diabetes 形状 |
| 估计器契约 | get_params/set_params、clone 未拟合、check_is_fitted 抛 NotFittedError、拟合属性下划线 |
| 分类 | LogisticRegression predict / predict_proba 行和为 1 / argmax 一致 |
| 回归 | Ridge 系数与闭式解 `(X'X + αI)^-1 X'y` 一致、R² 区间 |
| Pipeline | 嵌套参数 `clf__alpha` 读写、scaler 输出均值 0 方差 1 |
| 预处理 | SimpleImputer 填列均值、OneHotEncoder 编码 |
| 交叉验证 | KFold 5 折各 30 条且覆盖全部样本、StratifiedKFold 每折每类 10 条、cross_val_score 均值 > 0.9 |
| GridSearchCV | best_params_ / best_score_ / cv_results_ 候选数、refit 后 best_estimator_ 已拟合 |
| 度量 | accuracy == score、混淆矩阵求和 150、ROC AUC 完美排序为 1、classification_report |
| 聚类 | KMeans 3 个中心、score == -inertia、fit_predict == labels_ |
| ColumnTransformer | 数值标准化 + 类别独热，输出形状 (3, 4) |
| 元数据 | fit 接受 sample_weight |
| 契约测试 | 自写 MeanClassifier 通过 `check_estimator` |

**修测试时钉死的三个实测边角（全是我测试写错，查源码纠正的）：**

1. `C` 已弃用：`LogisticRegression().get_params()["C"]` 返回哨兵 `"deprecated"`，正则化强度现在是 `alpha`（`alpha = 1/C`）；默认 `solver` 也不再是 `"lbfgs"` 而是 `"auto"`，`_check_solver("auto", ...)` 对稠密数据仍解析为 `lbfgs`。
2. `check_estimator` 对自写估计器有三条硬性要求，缺一不可：`predict` 开头调 `check_is_fitted(self)`；`fit` 用 `validate_data(self, X, y)`（它负责设置 `n_features_in_`）；`predict` 用 `validate_data(self, X, reset=False)` 复核特征数。
3. `cross_val_predict` 的预测是每折测试集上的预测拼起来的，不是全量拟合的预测；`KFold.split` 返回的是下标，不是数据本身。

### 上游测试（子集，大库只跑与学习目标相关的部分）

| 文件 | 结果 |
| --- | --- |
| `sklearn/tests/test_base.py` + `sklearn/tests/test_pipeline.py` + `sklearn/model_selection/tests/test_split.py` | 491 通过、81 跳过 |
| `sklearn/model_selection/tests/test_validation.py` + `sklearn/model_selection/tests/test_search.py` + `sklearn/metrics/tests/test_classification.py` | 515 通过、190 跳过 |
| `sklearn/linear_model/tests/test_logistic.py` | 414 通过、1,605 跳过 |
| 合计 | **1,420 通过、1,876 跳过、0 失败** |

跳过主要是“需要可选依赖 / 特定平台 / 慢速标记”的用例。完整套件未跑（全库测试文件数以千计，单机跑完不现实）。

## 构建踩过的坑

1. **meson 不在 PATH 上**：`pip install meson` 只装了包，`meson-python` 找可执行文件时按 PATH 查——构建子进程的 PATH 里没有 venv 的 bin。解决：构建时 `export PATH="<venv>/bin:$PATH"` 再 `pip install --no-build-isolation -e .`。
2. **先装了 ninja 才报 meson 缺失**：`pip install -e .` 第一次失败只报了 `meson executable not found`，容易误以为是 ninja 的问题；其实 meson 与 ninja 是两个独立的包，都要装。
3. **构建约 6.5 分钟**：meson 编译 52 个 Cython 扩展，1.5 核共享 CPU 上约 6.5 分钟；`pip install -e .` 的输出被 `tail` 截断时看不到真实错误，排查时要把完整日志写进文件再看。

## 环境

- venv：`33-scikit-learn/.venv313`（CPython 3.13.18；numpy 2.5.5、scipy 1.18.1、joblib 1.6.0、narwhals、threadpoolctl、meson、ninja、cython、pytest）
- 克隆：`github-lab/scikit-learn/`（`--depth 1`，commit `ae2235c`）
- 可编辑安装：`pip install --no-build-isolation -e .`，`import sklearn` 得 `1.11.dev0`

## 记录位置

- 实验记录：本文件 `github-lab/33-scikit-learn/README.md`
- 自写验证：`github-lab/33-scikit-learn/test_sklearn_verify.py`（62/62）
- 台账：`github-lab/PROGRESS.md`（已更新为 23/100，下一个 #34 httpie/httpie）

## 诚实缺口

- 上游只跑了 6 个测试文件（1,006 通过），完整套件未跑；`sklearn/tests/test_common.py`（全量估计器合规检查）未跑。
- 只读了 base / pipeline / model_selection / metrics / linear_model（logistic）/ ensemble（forest）/ cluster（KMeans 入口）等核心文件；`svm`、`neighbors`、`decomposition`、`gaussian_process`、`neural_network`、`manifold`、`mixture`、`semi_supervised`、`preprocessing` 大部分、`feature_extraction`、`inspection` 只扫了结构或未读。
- 52 个 `.pyx` 的 Cython 实现只确认了入口与分工，未逐行读完。
- 没测 `set_output("pandas")`（venv 未装 pandas）、没测多线程/多进程并行加速比、没跑性能基准、没跑 `asv_benchmarks`。
- 没测 `HistGradientBoosting`、`SVC`、`DBSCAN` 等具体算法的端到端行为。
