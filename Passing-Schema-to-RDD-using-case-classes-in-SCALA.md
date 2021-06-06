There are two ways of providing schema to an RDD. I have written about StructType in my last post. Here we will see, How can we use scala case classes for the same purpose. 

**Note:** _Back in 2014, when Scala 2.11 was released, an important limitation was removed: “Case classes with > 22 fields are now allowed”. This may give you an indication that >22 limitation is completely removed from scala but that is not the case. This needs an entirely different post to discuss. (Hopefully I will do that sometime in future.) But for the purpose of passing Schema to RDD in spark, we can use case classes of more then 22 fields now._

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

* Now I am creating a case class with 4 fields which I am taking from `newsNoHeader.first()`. <br>
`case class NewsData(publish_time:Long,feed_code:String,source_url:String,headline_text:String)` <br>

* Apply case classes on RDD. <br>
`val newsData=newsNoHeader.map(_.split(",")).map( record => NewsData(record(0).trim.toLong,record(1).trim,record(2).trim,record(3).trim))`

* Convert RDD to DF. <br>
` val newsDataDF=newsData.toDF` <br>

* Verify the schema and data. <br>
`newsDataDF.printSchema` <br>
`newsDataDF.select("publish_time","headline_text").show(10)` <br>

