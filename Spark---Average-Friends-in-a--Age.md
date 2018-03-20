**Step1:**
     Download data set from [Fake_Friends](http://media.sundog-soft.com/Udemy/fakefriends.csv)

**Step 2:**
     Copy fakefriends.csv to one of the nodes of cluster **/tmp** folder

**Step 3:**
    Move fakefriends.csv to hdfs Path (**/user/[USER_DIR]/**)

              hadoop fs -put /tmp/fakefriends.csv /user/[USER_DIR]/

**Step 4:**
     Run your spark job [Don't forget to change the hdfs path in your pyspark program according to your cluster hdfs path]
         
        spark-submit --master yarn-client --queue default  --executor-memory 1G  friends-fake.py

