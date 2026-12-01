# Spark Connect, ML, and Extension APIs

- [Extension APIs, plugins, and query planning hooks](#extension-apis-plugins-and-query-planning-hooks)
- [Graph processing](#graph-processing)
- [Machine learning, models, and evaluation](#machine-learning-models-and-evaluation)
- [Spark Connect clients, sessions, and execution](#spark-connect-clients-sessions-and-execution)
- [SparkR APIs and interoperability](#sparkr-apis-and-interoperability)

## Extension APIs, plugins, and query planning hooks

### Adaptive query optimizer extensions (3.2.3)

`SparkSessionExtensions` can register optimizer rules for Adaptive Query Execution. These rules can work on plans after runtime statistics become available. [SPARK-38697](https://issues.apache.org/jira/browse/SPARK-38697)

### Binary compatibility for extensions (4.0.1)

Spark restores binary compatibility for MLlib's `Param` class and for calls to `parseDataType` from previously compiled code.

### Custom adaptive query cost evaluator (3.2.0)

Set `spark.sql.adaptive.customCostEvaluatorClass` to the fully qualified name of a `CostEvaluator` implementation to control how Adaptive Query Execution scores candidate plans. [SPARK-35794](https://issues.apache.org/jira/browse/SPARK-35794)

### Executor plugin task callbacks (3.1.1)

An `ExecutorPlugin` can implement `onTaskStart()`, `onTaskSucceeded()`, and `onTaskFailed(TaskFailedReason)` to observe task lifecycle events on the executor. [SPARK-33088](https://issues.apache.org/jira/browse/SPARK-33088)

### Optimizer rule exclusions (2.4.0)

Set `spark.sql.optimizer.excludedRules` to a comma-separated list of optimizer rule names to disable selected rules for a session, for example `SET spark.sql.optimizer.excludedRules=org.apache.spark.sql.catalyst.optimizer.ConstantFolding`. Rules required for correctness can still run. [SPARK-24802](https://issues.apache.org/jira/browse/SPARK-24802)

### Plan normalization for cache lookup (3.4.0)

A Spark SQL extension can register an `injectPlanNormalizationRule` with `SparkSessionExtensions` so equivalent logical plans can match the same cache entry. The rule must preserve the query result. [SPARK-41183](https://issues.apache.org/jira/browse/SPARK-41183)

### Post-planner rules for adaptive queries (3.5.1)

Register a physical-plan rule with `extensions.injectQueryPostPlannerStrategyRule(_ => myRule)`, where `extensions` is a `SparkSessionExtensions` instance and `myRule` is a `Rule[SparkPlan]`. Adaptive Query Execution applies the rule after physical planning and before creating query stages. [SPARK-46170](https://issues.apache.org/jira/browse/SPARK-46170)

### Spark driver plugins and executor metrics (3.0.0)

A `SparkPlugin` can supply both a driver plugin and an executor plugin. Register executor gauges and counters from `ExecutorPlugin.init` through `PluginContext.metricRegistry()` to publish them through Spark's metrics system. [SPARK-29396](https://issues.apache.org/jira/browse/SPARK-29396), [SPARK-28091](https://issues.apache.org/jira/browse/SPARK-28091)

### Spark session extension discovery (3.2.0)

An extension JAR can register a `SparkSessionExtensionsProvider` through Java's service loader. Put the implementation's fully qualified class name in `META-INF/services/org.apache.spark.sql.SparkSessionExtensionsProvider` in the JAR. [SPARK-35380](https://issues.apache.org/jira/browse/SPARK-35380)

## Graph processing

### Canonical edge orientation in GraphX (1.3.0)

GraphX can convert an existing graph to canonical edge orientation, with edges directed from the lower vertex ID to the higher one. [SPARK-4917](https://issues.apache.org/jira/browse/SPARK-4917)

### Configurable Bagel storage level (0.7.2)

Bagel lets you choose a storage level for its computation data.

### GraphX alpha (0.9.0)

Build graphs from RDDs and extract subgraphs in a Spark application or from `spark-shell`. The alpha includes Pregel for iterative graph computation and algorithms for PageRank, connected components, strongly connected components, SVD++, and triangle counting. [GraphX 0.9.0 API](https://spark.apache.org/docs/0.9.0/api/graphx/index.html#org.apache.spark.graphx.Graph)

### GraphX in Maven assemblies (0.9.1)

The Spark assembly JAR produced by a Maven build now includes GraphX.

### GraphX message aggregation (1.2.0)

GraphX graduates from alpha with a stable API. Use `aggregateMessages` in place of the deprecated triplet-based aggregation API.

### GraphX PageRank normalization (3.2.0)

To obtain unnormalized ranks from fixed-iteration PageRank, call `PageRank.runWithOptions(graph, 10, 0.15, None, normalized = false)`. [SPARK-35357](https://issues.apache.org/jira/browse/SPARK-35357)

### GraphX Pregel checkpoints (2.2.0)

Set `spark.graphx.pregel.checkpointInterval` to a positive number of iterations and configure a checkpoint directory with `SparkContext.setCheckpointDir`. Periodic checkpoints can prevent stack overflows in long Pregel runs.

### GraphX vertex and edge storage levels (1.1.0)

Set separate storage levels for a graph's vertex and edge datasets to control how Spark stores each one. [SPARK-1991](https://issues.apache.org/jira/browse/SPARK-1991)

### Merging duplicate GraphX vertices (1.1.1)

When you supply `mergeFunc` to `VertexRDD.apply`, GraphX uses it to combine values that share a vertex ID. [SPARK-2062](https://issues.apache.org/jira/browse/SPARK-2062)

### Personalized PageRank in GraphX (1.4.0)

GraphX can run personalized PageRank to rank vertices relative to a chosen source vertex. [SPARK-5854](https://issues.apache.org/jira/browse/SPARK-5854)

### Removed Bagel API (2.0.0)

Spark drops Bagel. Port jobs that use its graph-processing API before upgrading.

## Machine learning, models, and evaluation

### ALS random seed (0.9.1)

Set a random seed for reproducible ALS initialization. [SPARK-1238](https://issues.apache.org/jira/browse/SPARK-1238)

### Binary logistic regression summaries (2.3.0)

For Scala or Java code that cast a `LogisticRegressionTrainingSummary` to `BinaryLogisticRegressionTrainingSummary`, use `model.binarySummary`. This API is experimental. In PySpark, `model.summary` works for both binary and multinomial models.

### ChiSquareSelector feature ranking (2.1.0)

`ChiSquareSelector` now ranks features by p-value, which accounts for degrees of freedom. The selected features can change for the same training data.

### Column count of `U` from indexed-row SVD (1.4.1)

When `IndexedRowMatrix.computeSVD` computes `U`, its column count matches the number of singular values returned in `s`. Use `s.size` when the decomposition retains fewer than the requested `k` components. [SPARK-8563](https://issues.apache.org/jira/browse/SPARK-8563)

### Copying ML pipeline components (1.4.0)

Some ML pipeline components in Spark 1.4.0 implement `copy` incorrectly. [SPARK-8151](https://issues.apache.org/jira/browse/SPARK-8151)

### Cosine distance in bisecting K-means (2.4.0)

Use `new BisectingKMeans().setDistanceMeasure("cosine")` for cosine distance. Set the same distance measure on `ClusteringEvaluator` when computing the silhouette score. [SPARK-22119](https://issues.apache.org/jira/browse/SPARK-22119)

### DataFrame-based power iteration clustering (2.4.0)

Use `spark.ml.clustering.PowerIterationClustering` to assign clusters from a DataFrame of pairwise similarities. For an edge DataFrame with `src`, `dst`, and `weight` columns, call `new PowerIterationClustering().setK(3).setWeightCol("weight").assignClusters(edges)`. [SPARK-15784](https://issues.apache.org/jira/browse/SPARK-15784)

### Decision tree language and class support (1.1.0)

MLlib adds Python and Java APIs for decision trees and supports classification with more than two classes. [SPARK-2478](https://issues.apache.org/jira/browse/SPARK-2478)

### Decision tree split thresholds (2.3.0)

Decision trees now use weighted midpoints for split thresholds. Retraining on the same input can produce different thresholds and predictions.

### Decision-tree leaf features (3.0.0)

On a fitted decision tree, call `model.setLeafCol("leaf_id").transform(examples)` to add the reached leaf index as a feature. [SPARK-13677](https://issues.apache.org/jira/browse/SPARK-13677)

### DeepSpeed training on Spark (3.5.0)

Use `DeepspeedTorchDistributor` to run a PyTorch training function with DeepSpeed across Spark workers. [SPARK-44264](https://issues.apache.org/jira/browse/SPARK-44264)

### Deprecated LDA model accessors (2.2.0)

`oldLocalModel` and `getModel` are deprecated on `spark.ml.LDAModel`. They expose models from the older `spark.mllib` API.

### Deprecated `LinearSVCModel.setWeightCol` (2.4.4)

Spark 2.4.4 deprecates `LinearSVCModel.setWeightCol` because it behaves incorrectly. The method is scheduled for removal in Spark 3.0.0. [SPARK-28780](https://issues.apache.org/jira/browse/SPARK-28780)

### Developer API ALS regularization (2.2.0)

`ALS.train()` in the Developer API now defaults `regParam` to `0.1`. Pass `regParam = 1.0` explicitly to preserve the previous regularization strength.

### Distributed block matrices (1.3.0)

MLlib adds `BlockMatrix` for distributed linear algebra on matrices stored as a grid of blocks. [SPARK-4409](https://issues.apache.org/jira/browse/SPARK-4409)

### Distributed PCA and SVD in PySpark (2.2.0)

The RDD-based `pyspark.mllib.linalg.distributed.RowMatrix` exposes `computePrincipalComponents(k)` and `computeSVD(k)` for distributed vector rows.

### Evaluator metric direction (1.5.0)

`Evaluator.isLargerBetter` tells model selection which direction to optimize. Metrics such as RMSE return their original sign. [SPARK-10097](https://issues.apache.org/jira/browse/SPARK-10097)

### Gaussian mixture clustering (1.3.0)

MLlib adds Gaussian mixture models for clustering, including training support in PySpark. [SPARK-5012](https://issues.apache.org/jira/browse/SPARK-5012)

### Graded relevance in ranking evaluation (3.4.0)

For `RankingMetrics.ndcgAt(k)`, pass a third array of relevance scores aligned with the ground-truth items. For example, the Scala input tuple `(Array(2, 1), Array(1, 2), Array(3.0, 1.0))` assigns relevance 3 to item 1 and relevance 1 to item 2. [SPARK-39446](https://issues.apache.org/jira/browse/SPARK-39446)

### Gradient descent convergence (1.5.0)

`GradientDescent` defaults to a convergence tolerance of `1e-3`, so training can stop before it reaches the requested iteration count. [SPARK-3382](https://issues.apache.org/jira/browse/SPARK-3382)

### Gradient-boosted regression predictions (1.4.1)

`GBTRegressionModel.predict` returns the continuous regression score directly. [SPARK-8736](https://issues.apache.org/jira/browse/SPARK-8736)

### Gradient-boosted tree validation tolerance (1.6.0)

`spark.mllib.tree.GradientBoostedTrees` interprets `validationTol` as a relative change from the previous validation error for larger errors. For errors below `0.01`, it uses an absolute change.

### Gradient-boosted trees in PySpark (1.3.0)

PySpark can train gradient-boosted trees through MLlib. [SPARK-5094](https://issues.apache.org/jira/browse/SPARK-5094)

### Implicit-feedback ALS (0.8.1)

MLlib can train an alternating least squares model on implicit feedback, such as interaction counts.

### Initial MLlib algorithm support (0.8.0)

The initial MLlib library includes support vector machines, logistic regression, regularized linear regression, K-means clustering, and alternating least squares for collaborative filtering.

### Java Params.setDefault calls (1.5.0)

`Params.setDefault` loses its Java varargs overload. Update Java callers that depend on that overload. [SPARK-9268](https://issues.apache.org/jira/browse/SPARK-9268)

### Keeping fitted models during validation (2.3.0)

In Scala and Java, `CrossValidator` and `TrainValidationSplit` can retain all fitted sub-models for inspection or saving. Enable this with `setCollectSubModels(true)` before fitting.

### Kryo serialization in PySpark implicit-feedback ALS (1.1.1)

PySpark's `ALS.trainImplicit` handles the serialization case that previously raised a `KryoException` during training. [SPARK-3990](https://issues.apache.org/jira/browse/SPARK-3990)

### Kryo serialization with MLlib ALS (1.0.2)

MLlib's ALS can train with `KryoSerializer` enabled. [SPARK-1977](https://issues.apache.org/jira/browse/SPARK-1977)

### Loading Spark 1.x ML models with vector columns (2.1.0)

The DataFrame-based ML API can load Spark 1.x models saved with `spark.mllib.linalg.Vector` columns.

### Loss by boosting iteration (2.4.0)

A fitted Scala gradient-boosted tree model can report validation loss after each iteration with `model.evaluateEachIteration(validationData)`. [SPARK-14682](https://issues.apache.org/jira/browse/SPARK-14682)

### ML feature attributes (1.4.0)

Spark ML exposes an API for describing features in column metadata. [SPARK-4588](https://issues.apache.org/jira/browse/SPARK-4588)

### ML pipeline API maturity (1.4.0)

Spark's DataFrame-based ML pipeline API graduates from alpha in 1.4. [Spark 1.4 release notes](https://spark.apache.org/releases/spark-release-1-4-0.html#spark-mlmllib)

### ML pipeline persistence (1.6.0)

ML pipelines can be saved and loaded. Check persistence support for every stage before relying on saving a pipeline, since only some `spark.ml` algorithms support it in 1.6. [SPARK-6725](https://issues.apache.org/jira/browse/SPARK-6725)

### ML vector and matrix types (2.0.0)

Use `org.apache.spark.ml.linalg` vector and matrix types with DataFrame-based `spark.ml` estimators and transformers. Update feature construction that uses `org.apache.spark.mllib.linalg`.

### MLlib imports in YARN client mode (1.0.1)

PySpark applications can import MLlib when running in YARN client mode. [SPARK-2172](https://issues.apache.org/jira/browse/SPARK-2172)

### MLlib in Python (0.9.0)

The first Python MLlib bindings operate on NumPy data and require Python 2.7 and NumPy 1.7. [Using MLlib in Python](https://spark.apache.org/docs/0.9.0/mllib-guide.html#using-mllib-in-python)

### MLlib KMeans runs deprecation (1.6.0)

The `runs` parameter in `spark.mllib.clustering.KMeans` is deprecated.

### MLlib native linear algebra dependencies (3.2.0)

Spark replaces the `com.github.fommil.netlib` dependencies with `dev.ludovic.netlib` 2.0. Update classpath overrides that target the old Netlib artifacts. [SPARK-35295](https://issues.apache.org/jira/browse/SPARK-35295)

### MLlib on Python 2.6 (0.9.2)

PySpark’s MLlib bindings now support Python 2.6. [SPARK-1421](https://issues.apache.org/jira/browse/SPARK-1421)

### MLlib training and evaluation (1.0.0)

MLlib adds decision trees for classification and regression, model evaluation functions, and L-BFGS for optimization. Distributed matrix algorithms now include SVD and PCA.

### MLlib vectors in PySpark dictionaries (1.2.1)

PySpark supports MLlib `Vector` values nested in a Python dictionary. [SPARK-5223](https://issues.apache.org/jira/browse/SPARK-5223)

### Model interchange (1.3.0)

MLlib adds initial support for importing and exporting models in an exchangeable format. Support covers a limited set of model types. [SPARK-4587](https://issues.apache.org/jira/browse/SPARK-4587)

### Multi-column bucketing and discretization (2.3.0)

`Bucketizer` accepts multiple columns in Scala, Java, and PySpark. `QuantileDiscretizer` gains multi-column support in Scala and Java.

### Multi-column one-hot encoding (2.3.0)

`OneHotEncoderEstimator` encodes multiple columns in Scala, Java, and PySpark and replaces the deprecated `OneHotEncoder` in this release.

```python
from pyspark.ml.feature import OneHotEncoderEstimator

encoded = OneHotEncoderEstimator(
    inputCols=["cityIndex", "regionIndex"],
    outputCols=["cityVector", "regionVector"],
).fit(df).transform(df)
```

### Multiclass logistic regression summaries in PySpark (3.0.0)

PySpark multiclass logistic regression returns `LogisticRegressionSummary`. Binary-only summary methods are available on `BinaryLogisticRegressionSummary` for binary models. [SPARK-31681](https://issues.apache.org/jira/browse/SPARK-31681)

### Multinomial logistic regression (1.3.0)

MLlib supports logistic regression for classification problems with more than two classes. [SPARK-2309](https://issues.apache.org/jira/browse/SPARK-2309)

### Naive Bayes label order (1.5.0)

`NaiveBayesModel.labels` is now sorted, so code that uses label positions should take the order from the model. [SPARK-8600](https://issues.apache.org/jira/browse/SPARK-8600)

### Negative input to implicit-feedback ALS (0.9.1)

MLlib’s implicit-feedback ALS accepts negative input ratings. [MLLIB-22](https://issues.apache.org/jira/browse/MLLIB-22)

### Nonnegative matrix factorization (1.1.0)

MLlib supports matrix factorization with nonnegativity constraints on the factors. [SPARK-1553](https://issues.apache.org/jira/browse/SPARK-1553)

### Online hypothesis tests on streams (1.6.0)

MLlib supports online hypothesis testing on Spark Streaming data for A/B experiments. [SPARK-3147](https://issues.apache.org/jira/browse/SPARK-3147)

### Parallel ALS predictions (0.9.0)

An ALS model can now predict ratings for multiple items in parallel.

### Parallel fitting for `OneVsRest` (2.3.0)

`OneVsRest` now fits its component classifiers serially by default (`parallelism=1`). Set `parallelism` explicitly to fit several models concurrently. `CrossValidator` and `TrainValidationSplit` also expose this parameter.

### Per-feature chi-square test results (3.1.1)

In PySpark, `ChiSquareTest.test(df, "features", "label", flatten=True)` returns one row per feature with `featureIndex`, `pValue`, `degreesOfFreedom`, and `statistic` columns. [SPARK-31301](https://issues.apache.org/jira/browse/SPARK-31301)

### Persistence of multi-column Bucketizer stages (3.2.3)

A `Bucketizer` configured with `splitsArray`, `inputCols`, and `outputCols` can be loaded after it has been saved. [SPARK-35542](https://issues.apache.org/jira/browse/SPARK-35542)

### Persistence of Python ML meta-estimators (3.1.1)

`CrossValidator`, `TrainValidationSplit`, and `OneVsRest` can save and load components implemented in Python when those estimators or evaluators support persistence. [SPARK-33520](https://issues.apache.org/jira/browse/SPARK-33520)

### PMML export for linear regression (2.4.0)

A fitted Scala `spark.ml` linear regression model can export PMML with `model.write.format("pmml").save(path)`. [SPARK-23783](https://issues.apache.org/jira/browse/SPARK-23783), [SPARK-11239](https://issues.apache.org/jira/browse/SPARK-11239)

### PMML export schema (4.0-migration)

MLlib's PMML exports use the `PMML-4_4` XML schema. Update validators or consumers that expect `PMML-4_3`.

### Power iteration clustering (1.3.0)

MLlib can cluster data expressed as pairwise similarities using power iteration clustering. [SPARK-4259](https://issues.apache.org/jira/browse/SPARK-4259)

### Precision at zero recall (2.3.0)

`BinaryClassificationMetrics.pr()` now starts at `(0.0, p)`, where `p` is the precision at the lowest recall point. Code that checks the curve's first point should accommodate the data-dependent precision.

### Public ML prediction APIs (1.4.0)

Custom predictors can build on Spark ML's public prediction developer APIs. [SPARK-5995](https://issues.apache.org/jira/browse/SPARK-5995)

### PySpark ML pipelines (1.3.0)

PySpark can use the DataFrame-based ML pipeline API introduced in Spark 1.2. [SPARK-4586](https://issues.apache.org/jira/browse/SPARK-4586)

### PySpark ML shared parameter setters (3.0.0)

The `pyspark.ml.param.shared.Has*` mixins drop their setters. In a custom stage using `HasInputCol`, set the parameter with `self.set(self.inputCol, value)`. [SPARK-29093](https://issues.apache.org/jira/browse/SPARK-29093)

### Raw prediction column in PySpark ML (3.3.1)

`MultilayerPerceptronClassifier.setParams(rawPredictionCol="scores")` can again set the raw prediction output column. [SPARK-40132](https://issues.apache.org/jira/browse/SPARK-40132)

### Reference levels in intercept-free `RFormula` (2.3.0)

With a formula such as `y ~ category - 1`, `RFormula` now includes the reference category when encoding the string column. Retraining with an intercept-free formula can therefore change the feature vectors.

### RegexTokenizer lowercasing (1.6.0)

`spark.ml.feature.RegexTokenizer` now lowercases input before tokenizing by default. Disable lowercasing if the output needs to preserve case.

### Regression evaluator score direction (1.4.1)

In 1.4.1, `RegressionEvaluator` negates error metrics so that a larger score corresponds to a smaller error during model selection. [SPARK-8468](https://issues.apache.org/jira/browse/SPARK-8468)

### Regression explained variance (1.5.0)

`RegressionMetrics.explainedVariance` now returns the average regression sum of squares. [SPARK-9005](https://issues.apache.org/jira/browse/SPARK-9005)

### Regression model coefficients (1.6.0)

Read `coefficients` on `spark.ml.classification.LogisticRegressionModel` and `spark.ml.regression.LinearRegressionModel`. The `weights` field is deprecated.

### Sample weights in ML clustering and evaluation (3.0.0)

`BisectingKMeans`, `KMeans`, `GaussianMixture`, `RegressionEvaluator`, and `BinaryClassificationEvaluator` accept a `weightCol`. For example, use `BisectingKMeans(weightCol="weight")` to fit with per-row weights. [SPARK-30351](https://issues.apache.org/jira/browse/SPARK-30351), [SPARK-29967](https://issues.apache.org/jira/browse/SPARK-29967), [SPARK-30102](https://issues.apache.org/jira/browse/SPARK-30102), [SPARK-24102](https://issues.apache.org/jira/browse/SPARK-24102), [SPARK-24103](https://issues.apache.org/jira/browse/SPARK-24103)

### Saving cross-validation submodels (3.0.1)

When submodel persistence is enabled, saving a `CrossValidatorModel` writes all collected submodels, including when there are more than three. [SPARK-32092](https://issues.apache.org/jira/browse/SPARK-32092)

### SchemaRDDs in ML pipelines (1.2.0)

The preview `org.apache.spark.ml` pipeline API uses `SchemaRDD` as the dataset type, so SQL query results can feed a sequence of learning stages directly. [SPARK-3530](https://issues.apache.org/jira/browse/SPARK-3530), [SPARK-3573](https://issues.apache.org/jira/browse/SPARK-3573)

### Sparse features in MLlib (1.0.0)

Use sparse feature vectors in Scala, Java, and Python with linear methods, k-means, and naive Bayes.

### Streaming linear regression (1.1.0)

MLlib can update a linear regression model as batches of training data arrive in a stream. [SPARK-2438](https://issues.apache.org/jira/browse/SPARK-2438)

### Streaming logistic regression (1.3.0)

Spark Streaming can update a logistic regression model online as training batches arrive. [SPARK-4979](https://issues.apache.org/jira/browse/SPARK-4979)

### Target encoding in Spark ML (4.0.0-update-2)

`TargetEncoder` learns a numeric encoding for a categorical feature from the training labels. For indexed categories and binary labels, fit it with `TargetEncoder(inputCol="category_index", outputCol="category_encoded", labelCol="label").fit(training)` from `pyspark.ml.feature`. [SPARK-37178](https://issues.apache.org/jira/browse/SPARK-37178)

### Training setters on tree models (2.1.0)

Training parameter setters on fitted tree and ensemble models are deprecated. Set training parameters on the estimator before calling `fit`.

### Tweedie generalized linear regression (2.2.0)

`GeneralizedLinearRegression` supports the Tweedie family. Set `variancePower` to specify the power relating the variance to the mean.

```python
from pyspark.ml.regression import GeneralizedLinearRegression

model = GeneralizedLinearRegression(family="tweedie", variancePower=1.5).fit(training)
```

### Validation rows for gradient-boosted trees (2.4.0)

Pass a Boolean validation flag column to the estimator, for example `new GBTClassifier().setValidationIndicatorCol("is_validation").fit(examples)`. Rows marked `true` supply the validation set. [SPARK-7132](https://issues.apache.org/jira/browse/SPARK-7132)

## Spark Connect clients, sessions, and execution

### Cloning a Spark Connect session (4.1.0-update-2)

Spark Connect clients can use the `CloneSession` RPC to create a separate session from an existing session. [SPARK-53455](https://issues.apache.org/jira/browse/SPARK-53455)

### Default read format in Scala Spark Connect (3.5.7)

In Scala Spark Connect, `spark.read.load(path)` uses the configured default data source when no `.format(...)` is specified.

### Duplicate result column names in Scala Connect (4.2.0-update-2)

The Scala Spark Connect client binds Arrow result columns by position, preserving the separate values of columns that share a name.

### gRPC status codes in Python Connect errors (4.1.0-update-2)

Python Spark Connect gRPC exceptions expose the gRPC status code so callers can distinguish transport error categories. [SPARK-51774](https://issues.apache.org/jira/browse/SPARK-51774)

### JDBC driver for Spark Connect (4.1.0)

JDBC clients can connect to a Spark Connect server using the Spark Connect JDBC driver.

### PySpark Connect Protobuf packaging (3.5.2)

The PySpark distribution includes `pyspark.sql.connect.protobuf`, which provides the generated Protobuf bindings for the Connect client. [SPARK-47762](https://issues.apache.org/jira/browse/SPARK-47762)

### Reattachment after closing a Spark Connect session (3.5.4)

Closing a Spark Connect session prevents clients from reattaching to its executions. [SPARK-50176](https://issues.apache.org/jira/browse/SPARK-50176)

### Reusing a local Spark Connect server (2026-10-apache-spark-release-notes)

Launch local PySpark with `SPARK_LOCAL_CONNECT_REUSE=1` to reuse a persistent local Connect server across runs.

### Spark Connect 3.5 clients with 4.0 servers (3.5.2)

Spark 3.5.2 addresses interoperability issues in `SparkSession.copyFromLocalToFs`, `pyspark.ml.connect.evaluation`, Python UDTFs, streaming query listeners, and streaming exception handling when a 3.5 client connects to a 4.0 server. [SPARK-48083](https://issues.apache.org/jira/browse/SPARK-48083), [SPARK-48084](https://issues.apache.org/jira/browse/SPARK-48084), [SPARK-48087](https://issues.apache.org/jira/browse/SPARK-48087), [SPARK-48089](https://issues.apache.org/jira/browse/SPARK-48089), [SPARK-48090](https://issues.apache.org/jira/browse/SPARK-48090)

### Spark Connect application mode (4.0.0)

Select the API mode at startup with `--conf spark.api.mode=connect` or `--conf spark.api.mode=classic`. Use the `--remote` argument to connect `spark-shell` to a Spark Connect server.

### Spark Connect client user agent (4.0.0-update-2)

Set `SPARK_CONNECT_USER_AGENT` in the client environment to identify the calling application in Spark Connect requests. [SPARK-45485](https://issues.apache.org/jira/browse/SPARK-45485)

### Spark Connect column-name validation

**4.1-migration.** In the PySpark Spark Connect client, a missing column accessed with `df["name"]` can surface as an error later. Set the environment variable `PYSPARK_VALIDATE_COLUMN_NAME_LEGACY=1` to validate the name during lookup.

**4.2-migration.** In the PySpark Spark Connect client, attribute access such as `df.name` now defers column name validation. The existing `PYSPARK_VALIDATE_COLUMN_NAME_LEGACY=1` opt-out also applies to attribute access.

### Spark Connect execution retries (4.0.1)

A second `ExecutePlan` request with the same `operationId` and plan reattaches to the existing execution.

### Spark Connect execution status and session cleanup (4.2.0)

Use the `GetStatus` API to monitor executions on the server. Set `SPARK_CONNECT_RELEASE_SESSION_ON_EXIT` to release the remote session when the client process exits.

### Spark Connect JDBC compatibility (2026-10-apache-spark-release-notes)

The driver supports `ARRAY`, `MAP`, and `STRUCT` results, plus primary-key, foreign-key, and type metadata through `DatabaseMetaData`. Client failures surface as `SQLException`, with SQLSTATE class `08` for connection errors.

### Spark Connect JDBC options (4.0.1)

Spark Connect reads JDBC option keys case-insensitively.

### Spark Connect local relation size limit (4.2.0-update-2)

Spark Connect can reject an oversized local relation at the client. This can affect DataFrames built from large in-memory inputs. [SPARK-55047](https://issues.apache.org/jira/browse/SPARK-55047)

### Spark Connect ML model persistence (3.5.8)

The `pyspark.ml.connect` model save and load routines drop support for pickle-based model files.

### Spark Connect session and operation inspection (2026-10-apache-spark-release-notes)

The Spark Connect REST API can list and inspect sessions and operations. Use the exposed operation IDs to correlate requests end to end.

### Spark Connect session IDs (4.0.0)

A Connect URL in `SPARK_REMOTE` can specify a session ID as a semicolon-delimited `session_id` parameter. For example, `sc://localhost:15002/;session_id=<uuid>` targets the session identified by that UUID.

### Spark ML imports with Spark Connect (4.0.0-update-2)

Use the standard `pyspark.ml` namespace for supported Spark ML operations in a Connect session. The `pyspark.ml.connect` namespace is deprecated. [SPARK-50812](https://issues.apache.org/jira/browse/SPARK-50812), [SPARK-50828](https://issues.apache.org/jira/browse/SPARK-50828)

### Structured Streaming over Spark Connect (3.5.0)

Use `spark.readStream` and the resulting DataFrame's `writeStream` from a Spark Connect session in Python or Scala. [SPARK-42938](https://issues.apache.org/jira/browse/SPARK-42938)

### Third-party ML libraries in Spark Connect (3.5.6)

Spark Connect can run third-party Spark ML libraries that previously failed to execute on Connect.

### Unpivot in the Spark Connect Scala client (3.4.4)

The Spark Connect Scala client can execute both `DataFrame.unpivot` and its `melt` alias. [SPARK-49595](https://issues.apache.org/jira/browse/SPARK-49595)

## SparkR APIs and interoperability

### Arrow data exchange in SparkR (3.0.0)

Set `spark.sql.execution.arrow.sparkr.enabled=true` to enable Arrow transfers for SparkR's `createDataFrame()`, `collect()`, `dapply()`, and `gapply()`. [SPARK-26759](https://issues.apache.org/jira/browse/SPARK-26759)

### Distributed R functions (2.0.0)

Use `dapply` to run an R function per SparkDataFrame partition and `gapply` to run it per group. Use `spark.lapply` to run an R function over a local collection in parallel, for example to fit models with different hyperparameters.

### Explicit schemas for SparkR data sources (1.4.1)

Pass a schema to `read.df` to read data with specified field names and types. [SPARK-8085](https://issues.apache.org/jira/browse/SPARK-8085)

```r
schema <- structType(structField("name", "string"))
people <- read.df(sqlContext, "people.json", "json", schema = schema)
```

### Installing R packages on workers (2.1.0)

Use `spark.addFile` to distribute a third-party R package archive to workers for installation. [SPARK-17577](https://issues.apache.org/jira/browse/SPARK-17577)

### Minimum R version (3.0.1)

SparkR requires R 3.5 or later. [SPARK-32073](https://issues.apache.org/jira/browse/SPARK-32073)

### Nested lambdas in PySpark and SparkR (3.1.2)

Lambdas in nested higher-order DataFrame functions resolve their own arguments in PySpark and SparkR. For an array-of-arrays column in PySpark, use `df.select(F.transform("groups", lambda group: F.transform(group, lambda n: n + 1)))` with `pyspark.sql.functions` imported as `F`. [SPARK-35381](https://issues.apache.org/jira/browse/SPARK-35381), [SPARK-35382](https://issues.apache.org/jira/browse/SPARK-35382)

### Spark packages at SparkR initialization (1.4.1)

Pass Maven coordinates via `sparkPackages` in `sparkR.init()` to load Spark packages when the R application starts. [SPARK-8506](https://issues.apache.org/jira/browse/SPARK-8506)

### SparkR Arrow package compatibility

**3.0.1.** SparkR supports version 1.0.0 of the Arrow R package. [SPARK-32451](https://issues.apache.org/jira/browse/SPARK-32451)

**3.1.1.** SparkR’s Arrow integration requires version 1.0.0 or newer of the R `arrow` package. [SPARK-32452](https://issues.apache.org/jira/browse/SPARK-32452)

### SparkR catalog table creation (2.2.0)

SparkR deprecates `createExternalTable`. Use `createTable()` with `path` and `source` for an external table.

### SparkR distribution (1.4.0)

Spark 1.4 packages SparkR, which gives R programs access to distributed DataFrames, Spark's input and output formats, and Spark SQL. [Spark 1.4 R programming guide](https://spark.apache.org/docs/1.4.0/sparkr.html)

### SparkR formula interactions (1.6.0)

Use `:` to include a feature interaction in a model formula, as in `response ~ x1:x2`. [SPARK-9681](https://issues.apache.org/jira/browse/SPARK-9681)

### SparkR Gaussian mixture model loading (2.2.0)

SparkR adds log-likelihood to Gaussian mixture models. A model saved in SparkR 2.1 may fail to load in SparkR 2.2.

### SparkR generalized linear models (1.5.0)

SparkR supports R formulas for generalized linear models with binomial or Gaussian families and elastic-net regularization. [SPARK-6805](https://issues.apache.org/jira/browse/SPARK-6805)

### SparkR least-squares summaries (1.6.0)

Call `summary(model)` on an ordinary least-squares model in SparkR to get a subset of R-style regression statistics. [SPARK-9836](https://issues.apache.org/jira/browse/SPARK-9836)

### SparkR model coverage

**2.0.0.** SparkR adds naive Bayes, k-means, and survival regression.

**2.1.0.** SparkR adds LDA, Gaussian mixture models, ALS, random forests, gradient-boosted trees, and multinomial logistic regression.

### SparkR on YARN (1.5.0)

SparkR applications can run in YARN cluster deploy mode. [SPARK-6797](https://issues.apache.org/jira/browse/SPARK-6797)

### SparkR quantiles across columns (2.2.0)

Pass a vector of column names to compute the same probabilities for several columns in one `approxQuantile` call.

```r
approxQuantile(df, c("price", "quantity"), c(0.25, 0.5), 0.01)
```

### SparkR runtime requirements (4.0.0-update-2)

SparkR requires at least Java 17. When using Arrow with SparkR, install version 10.0.0 or later of the R `arrow` package. [SPARK-45284](https://issues.apache.org/jira/browse/SPARK-45284), [SPARK-47923](https://issues.apache.org/jira/browse/SPARK-47923)

### SparkR UDF schemas in DDL form (2.3.0)

A SparkR UDF can declare its output schema with a DDL string such as `id BIGINT, label STRING`.

### Standalone SparkR installation (2.1.0)

The Spark 2.1 release builds a separately installable SparkR package.
