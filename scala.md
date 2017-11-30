# Scala configuration

You can add a `scala.rc` file with the arguments you want to pass to `fsc` or `scalac`

Example for adding to the classpath the scala files in a typical maven project structure and spark:  
> -classpath  
> src/main/scala  
> src/test/scala  
> ~/.m2/repository/org/apache/spark/spark-core_2.11/2.2.0/spark-core_2.11-2.2.0.jar  