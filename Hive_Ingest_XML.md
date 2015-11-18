# Ingest XML with Hive

Example from StackOverflow tags:

```xml
<?xml version="1.0" encoding="utf-8"?>
<tags>
  <row Id="1" TagName=".net" Count="194395" ExcerptPostId="3624959" WikiPostId="3607476" />
  <row Id="2" TagName="html" Count="337367" ExcerptPostId="3673183" WikiPostId="3673182" />
  <row Id="3" TagName="javascript" Count="692762" ExcerptPostId="3624960" WikiPostId="3607052" />
<!-- ......... -->
  <row Id="106934" TagName="jitter" Count="1" />
  <row Id="106935" TagName="klein-mvc" Count="1" />
</tags>
```
The file contains 38205 records (3 extra rows). The file size is relatively small - 3MB.


```bash
sudo mount -t vmhgfs .host:/host_data /home/cloudera/host_data
# sed -e '/<?xml/d' -e '/^\s*<\/\?tags>/d' -e 's/^\s*// host_data/Sandbox/StackOverflow/Tags.xml
```


## Upload the data into HDFS
    # Create directory in HDFS
    $ sudo -u hdfs hadoop fs -mkdir /user/hive/warehouse/stackoverflow_xml_tags

    # Upload the XML file into HDFS and strip the leading/trailing tags.
    $ sed -e '/<?xml/d' -e '/^\s*<\/\?tags>/d' -e 's/^\s*//' host_data/Sandbox/StackOverflow/Tags.xml | sudo -u hdfs hadoop fs -put - /user/hive/warehouse/stackoverflow_xml_tags/tags

    # Check the local file
    $ hdfs dfs -ls /user/hive/warehouse/stackoverflow_xml_tags

## Create View in Hive

    # Start beeline to interact with Hive
    $ beeline -u jdbc:hive2://quickstart:10000/default -n admin -d org.apache.hive.jdbc.HiveDriver

    CREATE EXTERNAL TABLE stack_overflow_xml_tags (tagxml string)  
    STORED AS TEXTFILE  
    LOCATION '/user/hive/warehouse/stackoverflow_xml_tags';

    -- check table available
    SELECT COUNT(*) FROM stack_overflow_xml_tags;

    -- Test xpath_string()
    > SELECT  
             xpath_string(tagxml, '/row/@Id'),
             xpath_string(tagxml, '/row/@TagName'),
             CAST(xpath_string(tagxml, '/row/@Count') AS INT),
             xpath_string(tagxml, '/row/@ExcerptPostId'),
             xpath_string(tagxml, '/row/@WikiPostId')
        FROM stack_overflow_xml_tags LIMIT 10;

    +------+-------------+---------+----------+----------+--+
    | _c0  |     _c1     |   _c2   |   _c3    |   _c4    |
    +------+-------------+---------+----------+----------+--+
    | 1    | .net        | 194395  | 3624959  | 3607476  |
    | 2    | html        | 337367  | 3673183  | 3673182  |
    | 3    | javascript  | 692762  | 3624960  | 3607052  |
    | 4    | css         | 249513  | 3644670  | 3644669  |
    | 5    | php         | 637111  | 3624936  | 3607050  |
    | 8    | c           | 151870  | 3624961  | 3607013  |
    | 9    | c#          | 694706  | 3624962  | 3607007  |
    | 10   | c++         | 314901  | 3624963  | 3606997  |
    | 12   | ruby        | 114418  | 3624964  | 3607043  |
    | 14   | lisp        | 3488    | 3656743  | 3656742  |
    +------+-------------+---------+----------+----------+--+
    10 rows selected (0.315 seconds)


    -- Id="106878" TagName="boost-spirit-x3" Count="2" ExcerptPostId="25824756" WikiPostId="25824755"

    > CREATE OR REPLACE VIEW default.v_stackoverflow_xml_tags(id, tag_name, cnt, excerpt_post_id, wiki_post_id)  
        AS SELECT  
                  xpath_string(tagxml, '/row/@Id'),
                  xpath_string(tagxml, '/row/@TagName'),
                  CAST(xpath_string(tagxml, '/row/@Count') AS INT),
                  xpath_string(tagxml, '/row/@ExcerptPostId'),
                  xpath_string(tagxml, '/row/@WikiPostId')
                  FROM default.stack_overflow_xml_tags;



    > SELECT COUNT(*) FROM v_stackoverflow_xml_tags;
    +--------+--+
    |  _c0   |
    +--------+--+
    | 38205  |
    +--------+--+
    1 row selected (26.911 seconds)


    > SELECT COUNT(*) num_tags, MAX(cnt) max_count FROM v_stackoverflow_xml_tags;
    +-----------+------------+--+
    | num_tags  | max_count  |
    +-----------+------------+--+
    | 38205     | 708533     |
    +-----------+------------+--+
    1 row selected (52.598 seconds)

    > SELECT tag_name, cnt FROM v_stackoverflow_xml_tags ORDER BY cnt DESC LIMIT 10;
    +-------------+---------+--+
    |  tag_name   |  cnt  |
    +-------------+---------+--+
    | java        | 708533  |
    | c#          | 694706  |
    | javascript  | 692762  |
    | php         | 637111  |
    | android     | 565019  |
    | jquery      | 528513  |
    | python      | 339678  |
    | html        | 337367  |
    | c++         | 314901  |
    | mysql       | 271138  |
    +-------------+---------+--+
    10 rows selected (65.217 seconds)

## Create External Table in Hive with Parsed Data

We want to play with Impala.

    > CREATE DATABASE stackoverflow;
    > USE stackoverflow;

    > CREATE EXTERNAL TABLE tags (
        id              STRING,
        tag_name        STRING,
        cnt             INT,
        excerpt_post_id STRING,
        wiki_post_id    STRING
     )
     ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'
        LOCATION '/user/hive/warehouse/stackoverflow/tags';
      
    > INSERT OVERWRITE TABLE tags SELECT * FROM default.v_stackoverflow_xml_tags;
    INFO  : Table stackoverflow.tags stats: [numFiles=1, numRows=38205, totalSize=1263787, rawDataSize=1225582]
    No rows affected (129.84 seconds)


    ----- Switch to Hue/Impala -----

    > invalidate metadata;
    > use stackoverflow;
    > SELECT COUNT(*), MAX(cnt) FROM tags;
