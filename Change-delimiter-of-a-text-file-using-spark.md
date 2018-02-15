Changing delimiters of delimited files is a common task for data engineers. Following is a quick step by step way to achieve this.
* Text file looks somewhat like this.
```
> cat rahul.txt
rahul,sorot
rahul,sorot
```
* Start the spark shell and read the text File.
```
scala> val rahul=sc.textFile("/user/beercafeguy/data/rahul/")
rahul: org.apache.spark.rdd.RDD[String] = /user/beercafeguy/data/rahul/ MapPartitionsRDD[1] at textFile at <console>:27

scala> rahul.count()
res0: Long = 2
```
Here I have copied the file to HDFS and reading from there.

* Change the delimiter using map ()
```
val rahulMapped=rahul.map(_.split(",").mkString("|"))
```
* That's all. Delimiter has been changed. Now you can verify the info using `take()` or `first()` and save the data to desired FS.
```
scala> rahulMapped.collect.foreach(println)
rahul|sorot
rahul|sorot
```
Above method is not advised for large files because collect will copy the whole content of the file to driver JVM.
Some of the alternate ways are following. 
```
scala> rahulMapped.take(2)
scala> rahulMapped.first()
```
* Finally save the data to FS.
```
scala> rahulMapped.saveAsTextFile("/user/beercafeguy/data/rahul_new/")
```

 