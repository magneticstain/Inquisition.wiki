# Introduction
Inquisition comes with a fully-featured REST API, implemented via the Celestial module. The API allows access to:
* alerts
* stats
* configurations
* auth (COMING SOON)

# Current Version
The API is currently on `v1`.

# Usage
Using the Inquisition API is very easy. The base URL for it is:
```
https://{BASE_MGMT_URL}/api/{API_VERSION_NUMBER}/{ENDPOINT}/?{PARAMETERS}
```

**`BASE_MGMT_URL`** - the URL for your management console - ex: https://inquisition.company.com/

**`MAJ_VERSION_NUMBER`** - the major version number of the API for the instance you're running - ex: v1, see the Current Version section for the currently supported versions

**`ENDPOINT`** - the endpoint you're querying - ex: alerts

**`PARAMETERS`** - specific parameters for your query - ex: alert_id=1&alert_type=0

## Endpoints
The inquisition supports several endpoints.
### Alerts
#### Summary
Allows users to access alert data.

#### Parameters
| Name | Shorthand | Type | Description |
|:----:|:---------:|:----:|:-----------:|
|`id`|`i`|`int`|Alert ID|
|`type`|`t`|`int`|Numberical ID of type of alert to search for. See https://github.com/magneticstain/Inquisition/wiki/Alert-Types|
|`after`|`a`|`int` or `str`|Start of time window to search for. Can be in epoch format or `YYYY-MM-DD HH:mm:SS`|
|`before`|`b`|`int` or `str`|End of time window to search for. Can be in epoch format or `YYYY-MM-DD HH:mm:SS`|
|`host`|`h`|`str`|Hostname of IP of device alert generated on|
|`src`|`s`|`str`|Source of traffic for alert|
|`dst`|`d`|`str`|Destination of traffic for alert|
|`order`|`o`|`str`|Field name to order results by|
|`limit`|`l`|`int`|Maximum number of results to return. **Set to `0` to return all results.**|

#### Example
```http
GET /api/v1/alerts/?i=10&t=0&a=2017-01-01&b=2018-01-01&h=45.0.0.64&s=0.0.0.0&d=0.0.0.0&o=alert_id&l=1
```

```json
[{"alert_id":10,"created":"2017-12-16 20:33:26","updated":"2017-12-16 20:33:26","alert_type":0,"host":"45.0.0.64","src_node":"0.0.0.0","dst_node":"0.0.0.0","alert_detail":"Host anomaly detected!","log_data":"{\"http_status_code\": \"200\", \"cache_hit_result\": \"TCP_HIT\", \"timestamp\": \"2005-04-29 05:01:06\", \"host\": \"45.0.0.64\"}"}]
```

### Stats
#### Summary
Allows users to access statistical data on various aspects of Inquisition.

#### Parameters
| Name | Shorthand | Type | Description |
|:----:|:---------:|:----:|:-----------:|
|`type`|`t`|`str`|Type of statistics to show. Available types: `parser`, `template`|
|`key`|`k`|`str`|Fetch statistical data of specific key in database. E.g. `stats:parser:parser_system_logs`|
|`name`|`n`|`str`|Fetch specific statistic from give stat records. E.g. `total_misses`, `avg_log_length`|

#### Example
Get stats for all parsers:
```http
GET /api/v1/stats/?t=parser
```

```json
{"status":"success","data_source":"default","data":{"stats:parser:2_fake_apache_logs":{"average_log_size":"0","average_log_length":"0","total_matches":"0","total_logs_processed":"0","average_log_processing_time":"0","total_misses":"0","total_log_processing_failures":"0"},"stats:parser:3_fake_bluecoat_logs":{"average_log_size":"0","average_log_length":"0","total_misses":"0","total_matches":"0","total_logs_processed":"0","average_log_processing_time":"0","total_log_processing_failures":"0"},"stats:parser:4_fake_dragon_ids_alert_logs":{"average_log_size":"0","average_log_length":"0","total_misses":"0","total_matches":"0","total_logs_processed":"0","average_log_processing_time":"0","total_log_processing_failures":"0"},"stats:parser:5_fake_cisco_pix_logs":{"average_log_size":"0","average_log_length":"0","total_matches":"0","total_logs_processed":"0","average_log_processing_time":"0","total_misses":"0","total_log_processing_failures":"0"}}}
```

Get specific stats:
```http
GET /api/v1/stats/?k=2_fake_apache_logs
```

```json
{"status":"success","data_source":"default","data":{"stats:parser:2_fake_apache_logs":{"average_log_size":"0","average_log_length":"0","total_matches":"0","total_logs_processed":"0","average_log_processing_time":"0","total_misses":"0","total_log_processing_failures":"0"}}}
```

Get only match stats for all templates:
```http
GET /api/v1/stats/?n=total_matches
```

```json
{"status":"success","data_source":"default","data":{"stats:parser:2_fake_apache_logs":{"total_matches":"15720"},"stats:parser:3_fake_bluecoat_logs":{"total_matches":"473"},"stats:parser:4_fake_dragon_ids_alert_logs":{"total_matches":"1990"},"stats:parser:5_fake_cisco_pix_logs":{"total_matches":"28445"}}}
```

### Tuning
#### Summary
Allows users to fetch and modify application configurations and settings within Inquisition.

#### Parameters
| Name | Shorthand | Type | Description |
|:----:|:---------:|:----:|:-----------:|
|`type`|`t`|`str`|Type of tuning data to query for. Available types: `all`,`cfg`,`parser`,`template`,`regex`,`field`,`field_type`,`ioc_source`,`ioc_field_mapping`,`parser_template_mapping`,`known_host`|
|`section`|`s`|`str`|Section of configuration file to query|
|`id`|`i`|`int`|ID of specific configuration item to query|
|`key`|`k`|`str` or `dict`|Key(s) for configuration or db item to query|
|`val`|`v`|`str` or `dict`|Value(s) associated with above keys for configuration/db item to query|

#### Example
```http
GET /api/v1/tuning/
```

```json
{"status":"success","data_source":"default","data":{"available_types":["all","cfg","parser","template","regex","field","field_type","ioc_source","ioc_field_mapping","parser_template_mapping","known_host"],"id_field_names":["parser_id","template_id","field_id","source_id","mapping_id","host_id"],"current_cfg":{"debug":{"sentry_api_key":"<REDACTED>"},"mysql_database":{"db_user":"inquisition","db_pass":"<REDACTED>","db_host":"127.0.0.1","db_port":"3306","db_name":"inquisition"},"log_database":{"host":"127.0.0.1","port":"6379"},"logging":{"logFile":"\/var\/log\/inquisition\/app.log","logLvl":"INFO","logFormat":"%(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s","enableMetricsMode":"0","printMatchValues":"1","verbose":"0"},"parsing":{"sleepTime":"2","numSleepsBetweenStats":"10","logTTL":"300","maxLogsToParse":"0"},"state_tracking":{"enableHazyStateTracking":"0","stateTrackingWaitNumLogs":"5"},"stats":{"keepPersistentStats":"1"},"learning":{"enableBaselineMode":"0","networkThreatDetectionSleepTime":"15","anomalyDetectionSleepTime":"5"},"alerting":{"maxTrafficNodeStdDev":"1.0"},"intel":{"sleepTime":"3600"},"caching":{"alert_expiration":"60","stat_expiration":"45","tuning_config_expiration":"0"}}}}
```

##### Get all config data
```http
GET /api/v1/tuning/?t=cfg
```

```json
{"status":"success","data_source":"default","data":{"debug":{"sentry_api_key":"<REDACTED>"},"mysql_database":{"db_user":"inquisition","db_pass":"<REDACTED>","db_host":"127.0.0.1","db_port":"3306","db_name":"inquisition"},"log_database":{"host":"127.0.0.1","port":"6379"},"logging":{"logFile":"\/var\/log\/inquisition\/app.log","logLvl":"INFO","logFormat":"%(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s","enableMetricsMode":"0","printMatchValues":"1","verbose":"0"},"parsing":{"sleepTime":"2","numSleepsBetweenStats":"10","logTTL":"300","maxLogsToParse":"0"},"state_tracking":{"enableHazyStateTracking":"0","stateTrackingWaitNumLogs":"5"},"stats":{"keepPersistentStats":"1"},"learning":{"enableBaselineMode":"0","networkThreatDetectionSleepTime":"15","anomalyDetectionSleepTime":"5"},"alerting":{"maxTrafficNodeStdDev":"1.0"},"intel":{"sleepTime":"3600"},"caching":{"alert_expiration":"60","stat_expiration":"45","tuning_config_expiration":"0"}}}
```

##### Get all config data in certain section
```http
GET /api/v1/tuning/?t=cfg&s=logging
```

```json
{"status":"success","data_source":"default","data":{"logFile":"\/var\/log\/inquisition\/app.log","logLvl":"INFO","logFormat":"%(asctime)s [ %(levelname)s ] [ %(name)s ] %(message)s","enableMetricsMode":"0","printMatchValues":"1","verbose":"0"}}
```

##### Get all fields
```http
GET /api/v1/tuning/?t=field
```

```json
{"status":"success","data_source":"default","data":[{"field_id":1,"field_name":"timestamp","updated":"2017-11-12 15:05:41","created":"2017-05-03 19:31:07","field_type":null},{"field_id":2,"field_name":"src_ip","updated":"2017-10-21 18:50:52","created":"2017-05-03 19:31:07","field_type":2}]}
```

##### Query for parser w/ ID 2
```http
GET /api/v1/tuning/?t=parser&i=2
```

```json
{"status":"success","data_source":"default","data":[{"parser_id":2,"parser_name":"fake_apache_logs","parser_log":"\/var\/log\/inquisition\/test_logs\/apache_access.log","created":"2017-05-03 19:30:00","updated":"2017-05-04 17:42:51","status":1}]}
```

##### Create new IOC source
```http
PUT /api/v1/tuning/

t=ioc_source
k={"fields":["source_type","source_name","endpoint"]}
v={"values":["http","test_ioc_src","http://test.carlso.net/endpoint/"]}
```

```json
{"status":"success","data_source":"default","data":{"id":"1"}}
```

##### Delete template w/ ID 5
```http
DELETE /api/v1/tuning/

t=template
i=5
```

```json
{"status":"success","data_source":"default","data":true}
```