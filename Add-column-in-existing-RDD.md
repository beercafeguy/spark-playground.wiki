This is a common requirement in case of mathematical RDDs. <br>

#### Note : I am using spark 1.6.0 for this example
 
* Load data using old spark API as follows. <br>  
`val numbersRDD=sc.textFile("/user/hchandra/data/numbers/")` <br>

There are other ways to load this kind of dummy data. For example. <br>
```
val numberDF=Seq((1,2),(3,4),(5,6)).toDF("a","b")
numberDF.schema // to get the schema object
numberDF.schema("a").dataType //to get the datatype of a column
```
* Create schema object for this data. <br>
```
val schema = new StructType()
  .add("col1", "int")
  .add("col2", "int")
  .add("col3", IntegerType)
  .add("col4", IntegerType)
  .add("col5",IntegerType)

schema.printTreeString //to see the schema
println(schema.prettyJson) // to print the schema in JSON form
```

* Add the schema to RDD to form the Data Frame
```
import org.apache.spark.sql.Row
val numberRows= numbersRDD.map(_.split(",")).map(numbers => Row(numbers(0).trim.toInt,numbers(1).trim.toInt,numbers(2).trim().toInt,numbers(3).trim.toInt,numbers(4).trim.toInt))
val numDF=sqlContext.createDataFrame(numberRows,schema)

numDF.show
```

* Now is the time to add another column in the RDD anf get back the RDD with 6 columns. For that, first I will create a function which will calculate the 6th column. For this example, I will just write a sum() which will add two numbers. <br>

`def sum(x:Int,y:Int):Int=x+y` <br>

* Lets add first and second column from RDD and form 6th column. <br>
```
val withAppendedColumns = numberRows.map(row => {
  val existingColumns = row.toSeq.toList
  val firstColumn = existingColumns(0).asInstanceOf[Int]
  val secondColumn = existingColumns(1).asInstanceOf[Int]
  val newColumnValue = sum(firstColumn,secondColumn)
  Row.fromSeq(existingColumns :+ newColumnValue)
})
```
* Finally, verify the data using some action. <br>
`withAppendedColumns.take(2).foreach(println)`
