#Developer Guide

##Contributing to Spark-Transformers

###Adding new models to Library
Adding new models to the library will involve these steps:
* Addition of a ModelInfo class, an implementation of [ModelInfo](https://github.com/Flipkart/spark-transformers/blob/master/models-info/src/main/java/com/flipkart/fdp/ml/modelinfo/ModelInfo.java) eg [LogisticRegressionModelInfo](https://github.com/Flipkart/spark-transformers/blob/master/models-info/src/main/java/com/flipkart/fdp/ml/modelinfo/LogisticRegressionModelInfo.java)

* Addition of a Transformer class, an implementation of [Transformer](https://github.com/Flipkart/spark-transformers/blob/master/models-info/src/main/java/com/flipkart/fdp/ml/transformer/Transformer.java) eg [LogisticRegressionTransformer](https://github.com/Flipkart/spark-transformers/blob/master/models-info/src/main/java/com/flipkart/fdp/ml/transformer/LogisticRegressionTransformer.java)

* Addition of a ModelInfoAdapter, an implementation of [ModelInfoAdapter](https://github.com/Flipkart/spark-transformers/blob/master/adapters/src/main/java/com/flipkart/fdp/ml/adapter/ModelInfoAdapter.java) eg [LogisticRegressionModelInfoAdapter](https://github.com/Flipkart/spark-transformers/blob/master/adapters/src/main/java/com/flipkart/fdp/ml/adapter/LogisticRegressionModelInfoAdapter.java)

*  Update the registry in [ModelInfoAdapterFactory](https://github.com/flipkart-incubator/spark-transformers/blob/master/adapters/src/main/java/com/flipkart/fdp/ml/ModelInfoAdapterFactory.java)
* Addition of a bridge test, eg [LogisticRegressionBridgeTest](https://github.com/Flipkart/spark-transformers/blob/master/adapters/src/test/java/com/flipkart/fdp/ml/adapter/LogisticRegressionBridgeTest.java)