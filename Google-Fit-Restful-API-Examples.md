# List DataSources

https://www.googleapis.com/fitness/v1/users/me/dataSources

# List of DataSource by DataType


# Aggregate Step Data 

Starting from 1/1/2016 to 2/1/2016. Data aggregate by week.

Not sure what Period.Type does.


    {
      "startTimeMillis":1451624400000,
      "endTimeMillis":1454302800000,
      "aggregateBy": [{
        "dataTypeName": "com.google.step_count.delta"
      }],
      "bucketByTime": { 
        "durationMillis": 604800000, /* Each bucket will be of this duration */
        "period": {
          "type":"week"
        } 
      }
    }
