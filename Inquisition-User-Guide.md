# Introduction
This user guide serves to help both introduce you to the functions and features of Inquisition, as well as serving as a reference for when needed.

# Installation
If you have not installed and configured Inquisition in your environment yet, now's the time to do it! Visit the [installation guide](https://github.com/magneticstain/Inquisition/wiki/Installing-Inquisition-Suite) for more info.

# Logging
Inquisition logs to `/var/log/inquisition/` by default, with our main application file being `app.log`. This can be changed by setting the `logFile` option under the `logging` section in your configuration file.

# Running the Main Application
To run inquisition, run the main python script with the desired parameters from your favorite shell.
```
/opt/inquisition/inquisition.py -h
```

## Available CLI Parameters
Use the `-h` flag to get a list of CLI options:
```
josh@jimmy1 ~ $ ~/Code/Inquisition/inquisition.py -h
usage: inquisition.py [-h] [-c CONFIG_FILE] [-k] [-t] [-l MAX_LOGS_TO_PARSE]

An advanced and versatile open-source SIEM platform

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG_FILE, --config-file CONFIG_FILE
                        Configuration file to be used
  -k, --config-check    Try running Inquisition up to after the configs are
                        read in and parsed
  -t, --test-run        Run Inquisition in test mode (read-only, debug-level
                        logs, single log processes)
  -l MAX_LOGS_TO_PARSE, --max-logs-to-parse MAX_LOGS_TO_PARSE
                        The maximum number of logs to parse before the parser
                        dies
josh@jimmy1 ~ $ 
```

## Configuring Inquisition
To specify your custom configuration, use the `-c` parameter with the file name of the config file:
```
/opt/inquisition/inquisition.py -c /opt/inquisition/conf/custom.cfg
```
To learn more about creating custom configurations and the different options Inquisition has, visit the [configuration guide]()

## Running Tests
Inquisition offers the ability to run configuration tests and full blown full test runs if you choose. To do that, we can use the `-k` and `-t` CLI parameters, respectively.

### Configuration Check
Running a configuration check will instantiate inquisition to make sure it can read and parse the configuration correctly and then exit.
```
/opt/inquisition/inquisition.py -c /opt/inquisition/conf/custom.cfg -k
```

From the application log:
```
2017-05-01 18:48:03,918 [ INFO ] [ lib.anatomize.Anatomize ] starting Anatomize engine...
2017-05-01 18:48:03,921 [ INFO ] [ lib.anatomize.Anatomize ] all database connections established [ SUCCESSFULLY ]
2017-05-01 18:48:03,925 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 5 ] templates for [ PARSER ID: 2 // NAME: fake_apache_logs // READING FROM LOG FILE: /var/log/fake_apache_logs/access_log.log // OFFSET FILE: /opt/inquisition/tmp/2_fake_apache_logs.offset ]
2017-05-01 18:48:03,929 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 4 ] templates for [ PARSER ID: 3 // NAME: fake_bluecoat_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/bluecoat/Demo_log_001.log // OFFSET FILE: /opt/inquisition/tmp/3_fake_bluecoat_logs.offset ]
2017-05-01 18:48:03,930 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 3 ] templates for [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ]
2017-05-01 18:48:03,931 [ INFO ] [ lib.anatomize.Anatomize ] configuration check is SUCCESSFUL, exiting...
```

### Complete Test Run
If you would like to read in the configuration of your choice and then see how it performs in a testing fashion, you can use the `-t` flag:
```
/opt/inquisition/inquisition.py -c /opt/inquisition/conf/custom.cfg -t
```

Application logs:
```
2017-05-01 18:52:16,972 [ INFO ] [ lib.anatomize.Anatomize ] starting Anatomize engine...
2017-05-01 18:52:16,975 [ INFO ] [ lib.anatomize.Anatomize ] all database connections established [ SUCCESSFULLY ]
2017-05-01 18:52:16,978 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 5 ] templates for [ PARSER ID: 2 // NAME: fake_apache_logs // READING FROM LOG FILE: /var/log/fake_apache_logs/access_log.log // OFFSET FILE: /opt/inquisition/tmp/2_fake_apache_logs.offset ]
2017-05-01 18:52:16,980 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 4 ] templates for [ PARSER ID: 3 // NAME: fake_bluecoat_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/bluecoat/Demo_log_001.log // OFFSET FILE: /opt/inquisition/tmp/3_fake_bluecoat_logs.offset ]
2017-05-01 18:52:16,982 [ INFO ] [ lib.anatomize.Anatomize ] loaded [ 3 ] templates for [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ]
2017-05-01 18:52:16,984 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:16,987 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 2 // NAME: fake_apache_logs // READING FROM LOG FILE: /var/log/fake_apache_logs/access_log.log // OFFSET FILE: /opt/inquisition/tmp/2_fake_apache_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:16,990 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:16,990 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:16,990 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:16,997 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 3 // NAME: fake_bluecoat_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/bluecoat/Demo_log_001.log // OFFSET FILE: /opt/inquisition/tmp/3_fake_bluecoat_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:16,998 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:17,021 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 3 // NAME: fake_bluecoat_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/bluecoat/Demo_log_001.log // OFFSET FILE: /opt/inquisition/tmp/3_fake_bluecoat_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:17,023 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:17,024 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:17,024 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:17,030 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:17,030 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY ]
2017-05-01 18:52:17,040 [ INFO ] [ lib.anatomize.Anatomize ] |-- PARSER STATS - PER RUN --| :: [ PARSER ID: 4 // NAME: fake_dragon_ids_alert_logs // READING FROM LOG FILE: /var/log/inquisition/test_logs/dragon/dragon.log.001.conv // OFFSET FILE: /opt/inquisition/tmp/4_fake_dragon_ids_alert_logs.offset ] :: [ NUM LOGS: { 0 } // RUN TIME: { 1s } // LOGS / SEC: { 0.0 } ]
2017-05-01 18:52:17,040 [ INFO ] [ lib.anatomize.Anatomize ] all templates loaded and parsers started [ SUCCESSFULLY
```

**NOTE:** As of this writing, a test run will read in, process, and send to the database, one log poll (of the entire target log file) before quitting.

# Exiting Inquisition
Since Inquisition forks itself into a separate parsing stream shortly after startup, the best way to close Inquisition is to use the `killall` command in Linux:
```
killall inquisition.py
```
There's currently an enhancement open to add application management tools for Inquisition on systemd and sysvinit-based systems. See [Issue #30](https://github.com/magneticstain/Inquisition/issues/30).