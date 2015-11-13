# XML Streaming in Hive

Hive offers a very powerful mechanism for MapReduce streaming. We will use the Hive's streaming to retrieve the BBC RSS news feed (http://feeds.bbci.co.uk/news/rss.xml?edition=int).

We used Cloudera Quick Start 5.4.2-0, running on VMWare Workstation Player 12.

## Create a Python streaming transformer

Let's first create a Python script that reads all the news titles from the RSS feed and outputs them to the standard output.

Because the RSS feed is in XML format, we are going to need a XML For the purpose of this experiment, we are going to use Python's ElementTree XML parsing library

```python
import xml.etree.ElementTree as et
from urllib2 import urlopen

rss_url = 'http://feeds.bbci.co.uk/news/rss.xml?edition=int'

doc = et.parse(urlopen(rss_url))
for this_channel in doc.findall('channel'):
    for this_item in this_channel.findall('item'):
        for this_title in this_item.findall('title'):
            print this_title.text
```

#! python
# http://feeds.bbci.co.uk/news/rss.xml?edition=int
# http://stackoverflow.com/questions/7693535/what-is-a-good-xml-stream-parser-for-python
# http://andreyfradkin.com/posts/2013/06/15/combining-hive-and-python/
# http://spryinc.com/blog/guide-user-defined-functions-apache-hive
# http://www.tutorialspoint.com/python/pdf/python_xml_processing.pdf
# http://www.tutorialspoint.com/python/python_xml_processing.htm

# http://www.pcworld.com/article/2862985/how-to-create-and-distribute-an-instructional-screencast-video-for-free.html

"""
ADD FILE /home/cloudera/sandbox/bbc.py;

SELECT TRANSFORM ('a')
USING 'python bbc.py' AS (title);

CREATE TABLE ttt AS
SELECT TRANSFORM ('a')
USING 'python bbc.py' AS (title);

"""

