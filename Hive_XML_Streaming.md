# XML Streaming in Hive

Hive offers a very powerful mechanism for MapReduce streaming. We will use the Hive's streaming to retrieve the BBC RSS news feed (http://feeds.bbci.co.uk/news/rss.xml?edition=int).

We used Cloudera Quick Start 5.4.2-0, running on VMWare Workstation Player 12.

## Create a Python streaming transformer

Let's first create a Python script that reads all the news titles from the RSS feed and outputs them to the standard output.

Because the RSS feed is in XML format, we are going to need a XML parsing library. For now we will use Python's ElementTree XML. It works very well for relatively small XML documents.

To retrieve the RSS feed we are using the urllib2.urlopen() function.

Fire your favorite text editor and enter the following Python script as `/home/cloudera/sandbox/bbc.py`.

```bash
mkdir /home/cloudera/sandbox
gedit /home/coludera/sandbox/bbc.py
```
```python
    #!/usr/bin/env python

    import xml.etree.ElementTree as et
    from urllib2 import urlopen

    # Define the RSS feed URL
    rss_url = 'http://feeds.bbci.co.uk/news/rss.xml?edition=int'

    # Retrieve and parse the RSS feed
    doc = et.parse(urlopen(rss_url))

    # Print all news titles
    for this_channel in doc.findall('channel'):
        for this_item in this_channel.findall('item'):
            for this_title in this_item.findall('title'):
                print this_title.text
```

Make the script executable.

```bash
   $ chmod +x /home/cloudera/sandbox/bbc.py
```

To test the script, simply execute it:

```bash
    $ ./bbc.py
```

Here is an example output:

```
    US air strike targets 'Jihadi John'
    Kurdish forces enter IS-held Sinjar
    Suu Kyi's NLD wins Myanmar landslide
    Asaro cleared over 'Goodfellas' heist
    Day of mourning after Beirut blasts
    US B-52s fly near China-built islands
    Elite SA university aims to drop Afrikaans
    Russia set to learn Olympics fate
    Court upholds California death penalty
    Neutron beam to 'un-burn' bone
    Bulgaria accused of 'migrant abuse'
    US obesity rates 'rising again'
    VIDEO: Indian maid: 'They cut my arm off'
    VIDEO: 'So many children' arrive on Lesbos
    VIDEO: Asaro leaves US court 'for a good meal'
    VIDEO: Speedy parallel park beats world record
    VIDEO: A giant worm and 3D whale in UK city
    VIDEO: Modi in the UK: Day one in 60 seconds
    VIDEO: Could stately homes close to the public?
    VIDEO: 'Lucky' Radcliffe gets Hollywood star
    Iran's hardliners fight back
    Vatican reforms may be starting to bite
    VIDEO: How long will Flash survive?
    The 'new normal' in commodity prices
    US serial bus thief 'steals Greyhound'
    Room for rent in Star Wars 'shrine'
    Eurozone economy slows in third quarter
    Mining companies fined over dam burst
    FBI accused on dark net attack
    Facebook launches Notify news app
    Motorhead drummer Phil Taylor dies
    Boyle 'disappointed' over Jobs flop
    Lost genetic history of Inca mummy
    Homeopathy 'could be blacklisted'
    Maternal mortality falls by almost 50%
    Ebola nurse 'has made full recovery'
    'Heavy partying led to car crash'
    White 'can win World Cup for England'
    The abandoned buildings of the Eastern bloc
    Afghanistan's first female conductor
    US lifts sanctions against Liberia
    Europe fund 'not enough' for Africa
    Nauru 'asylum teens' in Facebook plea
    Indian PM to give Wembley speech
    Europe jihadists 'recruiting for Iraq'
    Russia reveals nuclear torpedo plan
    Push for Venezuela to allow observers
    Venezuela leader's relatives charged
    Disguised Israelis raid Hebron hospital
    Algeria profile
    US lesbian couple to lose foster child
    Race protests spread on US campuses
    The art of a 'criminal lunatic' murderer
    Party bus could relive glory days
    A 'lost daughter' finds her way home
    What India and the UK love about each other
    Japan fires starting gun on sports hosting
    Tangerine: The movie shot on an iPhone
    The towns transformed by budget airlines
    Quiz of the week's news
    How to protect your online brand
    Coe must salvage athletics' credibility
    Letter from Africa: Tanzania's new wine gets to work
```

Now we are ready to integrate this script with Hive.

## Integrate Python XML Parser with Hive

Open the beeline:

```bash
$ beeline -u jdbc:hive2://quickstart:10000/default -n admin -d org.apache.hive.jdbc.HiveDriver
```

First we need to declare our python script in Hive:

```sql
0: jdbc:hive2://quickstart:10000/default> ADD FILE /home/cloudera/sandbox/bbc.py;
No rows affected (0.296 seconds)
```

And now we are ready to go.

```sql
SELECT TRANSFORM ('a')
USING 'python bbc.py' AS (title);
```

After a while we receive the result:

    +-------------------------------------------------------+--+
    |                         title                         |
    +-------------------------------------------------------+--+
    | US air strike targets 'Jihadi John'                   |
    | Kurdish forces enter IS-held Sinjar                   |
    | Suu Kyi's NLD wins Myanmar landslide                  |
    | Babies' bodies found in German home                   |
    | Day of mourning after Beirut blasts                   |
    | Asaro cleared over 'Goodfellas' heist                 |
    | US B-52s fly near China-built islands                 |
    | Elite SA university aims to drop Afrikaans            |
    | Russia set to learn Olympics fate                     |
    | Neutron beam to 'un-burn' bone                        |
    | Bulgaria accused of 'migrant abuse'                   |
    | US obesity rates 'rising again'                       |
    | VIDEO: Indian maid: 'They cut my arm off'             |
    | VIDEO: 'So many children' arrive on Lesbos            |
    | VIDEO: Asaro leaves US court 'for a good meal'        |
    | VIDEO: Speedy parallel park beats world record        |
    | VIDEO: A giant worm and 3D whale in UK city           |
    | VIDEO: Modi in the UK: Day one in 60 seconds          |
    | VIDEO: Could stately homes close to the public?       |
    | VIDEO: 'Lucky' Radcliffe gets Hollywood star          |
    | Iran's hardliners fight back                          |
    | Vatican reforms may be starting to bite               |
    | VIDEO: How long will Flash survive?                   |
    | The 'new normal' in commodity prices                  |
    | US serial bus thief 'steals Greyhound'                |
    | Room for rent in Star Wars 'shrine'                   |
    | Eurozone economy slows in third quarter               |
    | Mining companies fined over dam burst                 |
    | FBI accused on dark net attack                        |
    | Facebook launches Notify news app                     |
    | Motorhead drummer Phil Taylor dies                    |
    | Boyle 'disappointed' over Jobs flop                   |
    | Lost genetic history of Inca mummy                    |
    | Homeopathy 'could be blacklisted'                     |
    | Maternal mortality falls by almost 50%                |
    | Ebola nurse 'has made full recovery'                  |
    | 'Heavy partying led to car crash'                     |
    | Uefa's Villar Llona fined over bids                   |
    | The abandoned buildings of the Eastern bloc           |
    | Afghanistan's first female conductor                  |
    | US lifts sanctions against Liberia                    |
    | Europe fund 'not enough' for Africa                   |
    | Nauru 'asylum teens' in Facebook plea                 |
    | Indian PM to give Wembley speech                      |
    | Europe jihadists 'recruiting for Iraq'                |
    | Russia reveals nuclear torpedo plan                   |
    | Push for Venezuela to allow observers                 |
    | Venezuela leader's relatives charged                  |
    | Disguised Israelis raid Hebron hospital               |
    | Algeria profile                                       |
    | Court upholds California death penalty                |
    | US lesbian couple to lose foster child                |
    | The art of a 'criminal lunatic' murderer              |
    | Party bus could relive glory days                     |
    | A 'lost daughter' finds her way home                  |
    | What India and the UK love about each other           |
    | Japan fires starting gun on sports hosting            |
    | Tangerine: The movie shot on an iPhone                |
    | The towns transformed by budget airlines              |
    | Quiz of the week's news                               |
    | How to protect your online brand                      |
    | Coe must salvage athletics' credibility               |
    | Letter from Africa: Tanzania's new wine gets to work  |
    +-------------------------------------------------------+--+
    63 rows selected (29.065 seconds)
    0: jdbc:hive2://quickstart:10000/default> 

We can store the news headlines into a table for further processing.

```sql
CREATE TABLE bbc_news AS
  SELECT bbc.title AS news_headline,
         from_unixtime(unix_timestamp()) AS retrieved_ts
  FROM (
     SELECT TRANSFORM ('a')
     USING 'python bbc.py' AS (title)
  ) bbc;
```

Here we also added the current timestamp.

```sql
SELECT COUNT(*) AS num,
       SUBSTR(retrieved_ts, 1, 10) AS dt
  FROM bbc_news
 GROUP BY
       SUBSTR(retrieved_ts, 1, 10);
```

    +------+-------------+--+
    | num  |     dt      |
    +------+-------------+--+
    | 62   | 2015-11-13  |
    +------+-------------+--+
    1 row selected (30.514 seconds)


## Further discussion

The demonstrated approach has certain limitations. The ElementTree package we used builds a tree. This approach is not efficient in case of very big files. For parsing very big files we can:

* use SAX parser
* split the XML file in small chunks and parse each chunk individually.

## Retrieving Multiple Feeds

We can easily extend above approach into retrieving arbitrary RSS feed.

```python
#!/usr/bin/env python

import sys
import xml.etree.ElementTree as et
from urllib2 import urlopen

# Define the RSS feed URL

for line in sys.stdin:
    rss_url = line.strip()
    #rss_url = 'http://feeds.bbci.co.uk/news/rss.xml?edition=int'

    if rss_url == '':
       continue

    # Retrieve and parse the RSS feed
    doc = et.parse(urlopen(rss_url))

    # Print all news titles
    for this_channel in doc.findall('channel'):
        for this_item in this_channel.findall('item'):
            for this_title in this_item.findall('title'):
                print "{0}\t{1}".format(rss_url,this_title.text)
```

In this script the feed url is passed to the standard input. This makes it possible that we retrieve multiple feeds in the same query.

```sql
DROP TABLE IF EXISTS rss_feeds;
CREATE TABLE rss_feeds(
   feed_name STRING,
   feed_url STRING);

INSERT INTO rss_feeds VALUES ('BBC News', 'http://feeds.bbci.co.uk/news/rss.xml?edition=int');
INSERT INTO rss_feeds VALUES ('Reuters Technology', 'http://feeds.reuters.com/reuters/technologysectorNews');

ADD FILE /home/cloudera/sandbox/rss.py;

SELECT TRANSFORM (feed_url)
USING 'python rss.py' AS (feed_url, news_headline)
FROM rss_feeds;
```

