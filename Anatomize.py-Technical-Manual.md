# Introduction
Anatomize.py is part of the Inquisition suite, and is the portion responsible for reading in and parsing raw log files. This manual describes at a low-level how Anatomize.py works and expands on its background.

# Configuration
Anatomize has multiple configuration options that it can utilize.

## Databases
Anatomize.py uses two databases: [MySQL](https://en.wikipedia.org/wiki/MySQL) and [Redis](https://en.wikipedia.org/wiki/Redis). All of the configuration and other static data that Anatomize.py uses is stored in MySQL while Redis is used for stats and logs due to its high speed.

**NOTE**: for the purpose of this document and the general nomenclature if Inquisition's architecture, we can refer to the MySQL db and the Redis db as the Inquisition db and the log db, respectively.

To configure the settings for those, we can use this example:
```
[mysql_database]
db_user = inquisition
db_pass =
db_host = 127.0.0.1
db_port = 3306
db_name = inquisition

[log_database]
host = 127.0.0.1
port = 6379
```
|Section|Option|Summary|
|-------|------|---------------|
|**mysql_database**|`db_user`|The username of the database service account Inquisition should use for connecting to MySQL (default: 'inquisition'|
|**mysql_database**|`db_pass`|Password for the MySQL service account (default: blank)|
|**mysql_database**|`db_host`|MySQL server Anatomize.py (and other subapps) should connect to (default: 127.0.0.1)|
|**mysql_database**|`db_port`|Port to use for MySQL connection. **PROTIP**: this rarely needs changing. (default: 3306)|
|**mysql_database**|`db_name`|Name of the database Anatomize.py shouls connect to to grab its data (default: `inquisition`)|
|**log_database**|`host`|Hostname or IP of Redis server we should connect to and store data on (default: 127.0.0.1)|
|**log_database**|`port`|Port we should be using to connect to Redis server. **PROTIP**: this rarely needs changing. (default: 6379)|

## Application Logging
Settings concerned with logging that Anatomize.py performs are included in the `logging` section of the config file.
```
[logging]
logFile = /var/log/inquisition/app.log
logLvl = INFO
logFormat = %(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s
enableMetricsMode = 0
printMatchValues = 0
verbose = 0
```
|Section|Option|Summary|
|-------|------|---------------|
|**logging**|`logFile`| Filename to write application logs to.|
|**logging**|`logLvl`| Minimum level of logging to write to disk. For example, a setting of 'ERROR' will write logs with a severity level of ERROR and CRITICAL. (DEBUG\|INFO\|WARNING\|ERROR\|CRITICAL) (default: INFO)|
|**logging**|`logFormat`| Formatting of logs being written. More info on formatting syntax can be found in [the documentation for the logging library in Python](https://docs.python.org/3/library/logging.html#logging.Formatter) (default: `%(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s`|
|**logging**|`enableMetricsMode`| If enabled, write stat for run-based stats at the INFO level. This is handy for when performing metrics on Anatomize.py as it writes run-based stats (normally only written at `debug` level) at `info` level so the user can get the stats while not compromising performance (`debug` level writes every log, sometimes multiple times)|
|**logging**|`printMatchValues`| Specifies whether parser should write the values its templates match on to the log or not. This should be disabled if you are parsing sensitive information in your logs or are must abide by various compliance frameworks (e.g. PCI w/ credit card data in the logs).|
|**logging**|`verbose`| Specifies whether parser should write ALL data it processes to logs. Usually only useful for debugging or compliance.|

## Log Parsing
Configurations on what to do while parsing logs can be configured in the `parsing` section.
```
[parsing]
sleepTime = 2
numSleepsBetweenStats = 10
logTTL = 300
maxLogsToParse = 0
```
|Section|Option|Summary|
|-------|------|---------------|
|**parsing**|`sleepTime`|amount of time, in seconds, a parser should sleep for between parsing cycles (default: 2)|
|**parsing**|`numSleepsBetweenStats`|Number of sleeps the parser should go through before printing general stats in log (default: 10)|
|**parsing**|`logTTL`|Amount of time (in seconds) to store logs in the Log DB (default: 300)|
|**parsing**|`maxLogsToParse`|maximum number of logs any Anatomize.py parser should read in before exiting. If set to `0`, the parser will never stop reading. (default: 0)|

### State Tracking
There's also a separate section in the config file to setting how Anatomize.py tracks its polling of log files, appropriately called `state_tracking`:
```
[state_tracking]
enableHazyStateTracking = 0
stateTrackingWaitNumLogs = 5
```
|Section|Option|Summary|
|-------|------|---------------|
|**state_tracking**|`enableHazyStateTracking`|If set to true, it enables a feature called "[hazy state tracking](https://github.com/magneticstain/Inquisition/wiki/Anatomize.py-Technical-Manual#hazy-state-tracking)" (default: 0 [F])|
|**state_tracking**|`stateTrackingWaitNumLogs`|If hazy state tracking is enabled, this is the amount of logs Anatomize.py will wait before updating the offset file (default: 5)|

## Stats
`Stats` can also be configured here, although currently we only have a single configuration option for that section.
```
[stats]
keepPersistentStats = 1
```
|Section|Option|Summary|
|-------|------|---------------|
|**stats**|`keepPersistentStats`|If set to true, store stat data in the log db for easy and persistent access. More info on the stats DB can be found [here in the database schema summary page](). (default: 1 [T])|

# Parsers
After Anatomize.py has read in its configuration options, it will then begin starting its parsers. The configuration for parsers lives in the Inquisition database, within the `Parsers` table:
```
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| parser_id   | int(11)      | NO   | PRI | NULL    | auto_increment |
| parser_name | varchar(100) | NO   |     | NULL    |                |
| parser_log  | varchar(100) | NO   |     | NULL    |                |
| created     | datetime     | YES  |     | NULL    |                |
| updated     | datetime     | YES  |     | NULL    |                |
| status      | tinyint(1)   | NO   |     | 0       |                |
+-------------+--------------+------+-----+---------+----------------+
```
|Field|Summary|
|-----|-------|
|**parser_id**|Unique ID assigned to each parser|
|**parser_name**|General name of parser|
|**parser_log**|Log file for the parser to monitor and read in from|
|**created**|Date and time parser was created|
|**updated**|Date and time the last time a setting for a particular parser was changed|
|**status**|Flag denoting whether the parser is enabled or not;0 = Disabled && 1 = Enabled|

Anatomize.py forks each one off individually, with its own respective templates/misc. data.
```
josh     24910  0.0  0.0  65976 15440 pts/4    S    17:24   0:00 /usr/bin/python3 ./inquisition.py -c conf/dev.cfg
josh     24911  0.0  0.0  65976 15332 pts/4    S    17:24   0:00 /usr/bin/python3 ./inquisition.py -c conf/dev.cfg
josh     24912  0.0  0.0  65976 15204 pts/4    S    17:24   0:00 /usr/bin/python3 ./inquisition.py -c conf/dev.cfg
```

## Log Polling
Parsers will begin polling logs shortly after reading in their configurations and metadata. Anatomize.py uses [a Python library called Pygtail](https://github.com/bgreenlee/pygtail). This library is great at tailing text files, keeping track of where it's reading all along the way (or most of the time along the way, if hazy state tracking is enabled).

### State Tracking
When updating its state, each parser will update an offset file with two values: the inode of the file being tracked and the offset from the beginning of the file, in bytes. This offset file is stored in `/opt/inquisition/tmp/` with the naming conventon of `${PARSER_ID}_${PARSER_NAME}.offset`.

Ex.:
```
jimmy1 ~ # mysql inquisition -e "select parser_log from Parsers where parser_id = 2"
+--------------------------------------------------+
| parser_log                                       |
+--------------------------------------------------+
| /var/log/inquisition/test_logs/apache_access.log |
+--------------------------------------------------+
jimmy1 ~ # cat /opt/inquisition/tmp/2_fake_apache_logs.offset 
19142269
47240174
jimmy1 ~ # mysql inquisition -e "select parser_log from Parsers where parser_id = 2"
+--------------------------------------------------+
| parser_log                                       |
+--------------------------------------------------+
| /var/log/inquisition/test_logs/apache_access.log |
+--------------------------------------------------+
jimmy1 ~ # ls -li /var/log/inquisition/test_logs/apache_access.log 
19142269 -rw-r--r-- 1 josh josh 47240174 Apr 30 11:11 /var/log/inquisition/test_logs/apache_access.log
jimmy1 ~ # 
```

These files are written to (or automatically generated if they don't exist) after every log read in by a parser, *except* if hazy state tracking is enabled.

### Hazy State Tracking
Anatomize.py offers a feature called **hazy state tracking**. What this entails is adjusting the parsing engine to update the offset file every *X* logs read instead of after every log.

Enabling this setting lowers the overall amount of I/O a parser uses since it only has to make a write to disk *N / X* times instead of *N*. In a lot of cases, secondary storage is the bottleneck users will see Inquisition hit first, so turning this can increase the overall speed of Anatomize.py. This is especially true with server utilizing non-flash storage.

# Field Templates
Within each parser, there's a template store which the parser will run each log through during processing. 

After a log gets picked up from the log file by Pygtail, that log is then stripped of extraneous whitespace at the beginning and end of the log. After that, it's sent for parsing by putting it through a set of templates. These templates use a given regex value to extract a string from the log, which is then associated with a predefined field. Performing parsing this way allows extra modularity when configuring parsing, leading to less data and better performance.

Anatomize.py uses the `re` engine built-in to Python. More info on that can be found [here in the official python docs](https://docs.python.org/3/library/re.html).

After the field is parsed, it's stored in a bucket with other parsed fields from the given log. This bucked is then dumped to the log database for persistent storage.

# Log Storage
Logs are stored in a Redis database for quick insertion and retrieval; key characteristics to have when parsing large amounts of data.

After a parser finishes sending a log through its template store, and has filled it's field bucket, the values in that bucket are then grouped together and inserted into the log database.
```
127.0.0.1:6379> keys log:*
 1) "log:2_fake_apache_logs:2433638"
 2) "log:2_fake_apache_logs:2433641"
 3) "log:2_fake_apache_logs:2433636"
 4) "log:2_fake_apache_logs:2433639"
 5) "log:2_fake_apache_logs:2433642"
 6) "log:2_fake_apache_logs:2433643"
 7) "log:2_fake_apache_logs:2433644"
 8) "log:2_fake_apache_logs:2433637"
 9) "log:2_fake_apache_logs:2433635"
10) "log:2_fake_apache_logs:2433640"
127.0.0.1:6379> hgetall log:2_fake_apache_logs:2433635
 1) "http_user_agent"
 2) "\"Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_6; rv:1.9.6.20) Gecko/2016-10-19 14:11:31 Firefox/3.6.12\""
 3) "timestamp"
 4) "[04/May/2017:18:20:09 -0400]"
 5) "http_referrer"
 6) "\"http://www.smith.org/\""
 7) "http_request"
 8) "\"GET /wp-content HTTP/1.0\" 200"
 9) "src_ip"
10) "64.10.194.183"
127.0.0.1:6379>
```

The logs are set with a TTL, equal to the `logTTL` setting in the config file.

`main.cfg`:
```
logTTL = 30
```

Log DB:
```
127.0.0.1:6379> ttl log:2_fake_apache_logs:2433653
(integer) 20
127.0.0.1:6379> ttl log:2_fake_apache_logs:2433653
(integer) 15
127.0.0.1:6379> 
```

Once the logs are in the log db, Destiny.py will then sweep in and start analysis.