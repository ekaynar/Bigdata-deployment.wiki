# Requirements
Hive is using Hadoop. SO make sure you have Hadoop installed.

# 1. Download
```
wget http://apache.claz.org/hive/hive-2.1.1/apache-hive-2.1.1-bin.tar.gz
```
# 2. Installation
Extract the tar file
```
tar -xzf apache-hive-2.1.1-bin.tar.gz
cd apache-hive-2.1.1-bin
```
# 3. Set the HIVE_HOME & path in ~/.bashrc file
```
export HIVE_HOME=/root/apache-hive-2.1.1-bin
export PATH=$HIVE_HOME/bin/:$PATH
```
# 4. Create HDFS folders:
Before running Hive, you need to create the /tmp folder and a separate Hive folder in HDFS.
```
hadoop fs -mkdir /tmp 
hadoop fs -mkdir /user/hive/warehouse
hadoop fs -chmod g+w /tmp 
hadoop fs -chmod g+w /user/hive/warehouse
```
# 5. Delete the log4j-slf4j-impl-2.4.1.jar file
```
rm ~/apache-hive-2.1.1-bin/lib/log4j-slf4j-impl-2.4.1.jar
If you don't do so, you will face the below problem:
```
# 6. Initialize the database to be used with hive.
Before you run hive for the first time, run
```
schematool -initSchema -dbType derby
```
output:
```
which: no hbase in (/root/apache-hive-2.1.1-bin/bin/:/root/apache-maven-3.5.0/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/home/hadoop-2.7.0/bin:/root/mahout/bin:/root/bin)
Metastore connection URL:        jdbc:derby:;databaseName=metastore_db;create=true
Metastore Connection Driver :    org.apache.derby.jdbc.EmbeddedDriver
Metastore connection User:       APP
Starting metastore schema initialization to 2.1.0
Initialization script hive-schema-2.1.0.derby.sql
Initialization script completed
schemaTool completed
```
# 7. If you failed on step 5:
```
Metastore connection URL:        jdbc:derby:;databaseName=metastore_db;create=true
Metastore Connection Driver :    org.apache.derby.jdbc.EmbeddedDriver
Metastore connection User:       APP
Starting metastore schema initialization to 2.1.0
Initialization script hive-schema-2.1.0.derby.sql
Error: FUNCTION 'NUCLEUS_ASCII' already exists. (state=X0Y68,code=30000)
org.apache.hadoop.hive.metastore.HiveMetaException: Schema initialization FAILED! Metastore state would be inconsistent !!
Underlying cause: java.io.IOException : Schema script failed, errorcode 2
Use --verbose for detailed stacktrace.
*** schemaTool failed ***
```
This means the metastore already existed, but not in complete form. If you already ran hive befoe step 5, and then tried to initSchema and it's failing.
```
mv metastore_db metastore_db.tmp
schematool -initSchema -dbType derby
```
# 8. Run Hive
```
hive
```