Spark RDD can either infer schema from schema holding data sources like Hive Tables, JDBC Sources, parquet etc. or non schema holding data sources like CSV or we can pass externally. Following is the way to create schema using StructType. 
 ```
    import org.apache.spark.sql.types.DataTypes
    //or
    import org.apache.spark.sql.types.{StructType, StructField, StringType, IntegerType,FloatType}

    def buildSchema() : StructType = { 
    val schema = StructType( 
        Array(
            StructField("Id", DataTypes.IntegerType, nullable=true),
            StructField("name", DataTypes.StringType, nullable=true),
            StructField("num_pets", DataTypes.IntegerType, nullable=true),
            StructField("paid_in_full", DataTypes.BooleanType, nullable=true),           
            StructField("join_date", DataTypes.DateType, nullable=true)
        )
    )
    schema
 }
```
<br>
Other way of creating StructType objects is this format. <br>

```import import org.apache.spark.sql.types._
   val jsonSchema = new StructType().
       add("battery_level", LongType).
       add("c02_level", LongType).
       add("cca3",StringType).
       add("cn", StringType).
       add("device_id", LongType).
       add("device_type", StringType).
       add("signal", LongType).
       add("ip", StringType).
       add("temp", LongType).
     add("timestamp", TimestampType)
```
<br>
This schema can later be used to convert an RDD to DF. <br>

` val df=sqlContext.createDataFrame(rdd,buildSchema) ` <br>