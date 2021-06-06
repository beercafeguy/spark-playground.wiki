There are multiple ways to read data in CSV. Here I will use the basic way of doing this. <br>
<br>
Here I will use a dataset of [One Week of Global News Feeds](https://www.kaggle.com/therohk/global-news-week) provided on Kaggle. <br>

* Start spark shell <br>
`spark-shell --master yarn --conf spark.io.port=12090` <br>

* Read the source file. (Here I am reading file from HDFS but one can read from local FS as well) <br>
`val news=sc.textFile("/user/hchandra/data/news_week/news-week-aug24.csv")` 

* The first line of the file is header so I want that to be out of news data. (Don't worry, I will use that later for schema creation) <br>
`val newsNoHeader=news.filter(!_.contains("headline_text"))` <br>

* You can verify the data using count() or first() or take(number:Int) etc. <br>
`newsNoHeader.first()` <br>
`newsNoHeader.take(10)` <br>
`newsNoHeader.count` <br>

* To convert this data to dataframe, I want to provide schema pragmatically. So first I read the data from first line of file. (Basically that is the header.) <br>
`val header=news.first` <br>

* Import following classes in shell. <br>
`import org.apache.spark.sql.types.{StructType, StructField, StringType}` <br>
`import org.apache.spark.sql.Row`<br>

* In Spark, Schema will be provided in terms of StructType. So I will create struct type from header string. For simplicity purpose, I am making all columns as StringType. <br>
`val schema = StructType(header.split(",").map(fieldName ⇒ StructField(fieldName.trim, StringType, true)))`

* On the other side, for applying schema, we need to convert RDD[String] to RDD[Row]. <br>
`val newsRows=newsNoHeader.map(_.split(",")).map( record => Row(record(0).trim,record(1).trim,record(2).trim,record(3).trim))`

* Finally we will create DF with RDD[Row] and schema using sqlContext.createDataFrame API. <br>
`val newsDF=sqlContext.createDataFrame(newsRows,schema)` <br>

* To see if the data is available in correct format. Use show() <br>
`newsDF.show()`

* Schema of a DF can be verified using df.printSchema() <br>
`newsDF.printSchema` <br>
 