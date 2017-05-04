# Introduction
Anatomize.py is part of the Inquisition suite, and is the portion responsible for reading in and parsing raw log files. This manual describes at a low-level how Anatomize.py works and expands on its background.

# Configuration
Anatomize has multiple configuration options that it can utilize.

## Databases
Anatomize.py uses two databases: [MySQL](https://en.wikipedia.org/wiki/MySQL) and [Redis](https://en.wikipedia.org/wiki/Redis). All of the configuration and other static data that Anatomize.py uses is stored in MySQL while Redis is used for stats and logs due to its high speed.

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
```
|Section|Option|Summary|
|-------|------|---------------|
|**logging**|`logFile`| Filename to write application logs to.|
|**logging**|`logLvl`| Minimum level of logging to write to disk. For example, a setting of 'ERROR' will write logs with a severity level of ERROR and CRITICAL. (DEBUG|INFO|WARNING|ERROR|CRITICAL) (default: INFO)|
|**logging**|`logFormat`| Formatting of logs being written. More info on formatting syntax can be found in [the documentation for the logging library in Python](https://docs.python.org/3/library/logging.html#logging.Formatter) (default: `%(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s`|
|**logging**|`enableMetricsMode`| If enabled, write stat for run-based stats at the INFO level. Ex: `2017-04-25 20:33:53,869 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 2 // NAME: fake_apache_logs // READING FROM LOG FILE: /var/log/fake_apache_logs/access_log.log // OFFSET FILE: /opt/inquisition/tmp/2_fake_apache_logs.offset ] :: [ NUM LOGS: 212085 // RUN TIME: 48s // LOGS / SEC: 4418.4375 ]`. This is handy for when performing metrics on Anatomize.py as it writes run-based stats (normally only written at `debug` level) at `info` level so the user can get the stats while not compromising performance (`debug` level writes every log, sometimes multiple times)|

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
|**parsing**|`logTTL`|How long Anatomize.py should keep any raw log in the log DB for, in seconds (default: 300)|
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
|**state_tracking**|`enableHazyStateTracking`|If set to true, it enables a feature called "[hazy state tracking]()" (default: 0 [F])|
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

# Field Templates

# Log Storage