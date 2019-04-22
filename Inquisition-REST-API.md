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
|`type`|`t`|`string`|Type of statistics to show. Available types: `parser`, `template`|
|`key`|`k`|`string`|Fetch statistical data of specific key in database. E.g. `stats:parser:parser_system_logs`|
|`name`|`n`|`string`|Fetch specific statistic from give stat records. E.g. `total_misses`, `avg_log_length`|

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
Allows users to fetch and modify application configurations within Inquisition.

IN PROGRESS

#### Parameters
| Name | Shorthand | Type | Description |
|:----:|:---------:|:----:|:-----------:|
|||||

#### Example
```http
GET /api/v1/tuning/
```

```json

```