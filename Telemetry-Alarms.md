Get list of alarms
==================

* Visibility: public
* Authentication: requires Viewer|Admin

Request:
```
GET /v1/alarms?from={time}&to={time}&order={order}&skip={count}&limit={count}&devices={list of IDs}
```

Query parameters:

| Name    | Type      | Example     | Description | 
|---------|-----------|-------------|-------------|
| from    | datetime* | NOW-PT24H   | The start of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| to      | datetime* | NOW         | The end of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| order   | string    | desc        | Whether to sort the result from the oldest (asc) or the most recent (desc) |
| skip    | int       | 0           | How many records to skip, used to paginate through the global list of alarms|
| limit   | int       | 50          | How many records to return, used to paginate through the global list of alarms|
| devices | list*     | id1,id6,xyz | A filter used to request alarms for specific devices |

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
    "Items": [
        {
            "Id": "3b86f221-ebf0-4ada-98fb-a718e8213096",
            "DateCreated": "2017-08-04T17:33:00+00:00",
            "DateModified": "2017-08-04T17:33:00+00:00",
            "Description": "Excessive speed: 10",
            "DeviceId": "Simulated.Truck.1",
            "Status": "open",
            "Rule": {
                "Id": "fakeRuleId-66",
                "Severity": "critical",
                "Description": "A fake rule about speed",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-66"
                }
            },
            "ETag": "\"2b0046ba-0000-0000-0000-597fb85b0000\"",
            "$metadata": {
                "$type": "Alarms;v1",
                "$uri": "/v1/alarms/3b86f221-ebf0-4ada-98fb-a718e8213096"
            }
        },
        {
            "Id": "87970df3-aa5a-4a12-9479-88bfb397b12f",
            "DateCreated": "2017-08-04T17:33:00+00:00",
            "DateModified": "2017-08-04T17:33:00+00:00",
            "Description": "Excessive speed: 10",
            "DeviceId": "Simulated.Truck.1",
            "Status": "open",
            "Rule": {
                "Id": "fakeRuleId-66",
                "Severity": "critical",
                "Description": "A fake rule about speed",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-66"
                }
            },
            "ETag": "\"2b0045ba-0000-0000-0000-597fb85b0000\"",
            "$metadata": {
                "$type": "Alarms;v1",
                "$uri": "/v1/alarms/87970df3-aa5a-4a12-9479-88bfb397b12f"
            }
        }
    ],
    "$metadata": {
        "$type": "Alarms;v1",
        "$uri": "/v1/alarms"
    }
}
```

Get alarm details
=================

* Visibility: public
* Authentication: requires Viewer|Admin

Request:
```
GET /v1/alarms/{id}
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
    "Id": "3b86f221-ebf0-4ada-98fb-a718e8213096",
    "DateCreated": "2017-08-03T19:20:57+00:00",
    "DateModified": "2017-08-03T19:20:57+00:00",
    "Description": "Excessive speed: 10",
    "DeviceId": "Simulated.Truck.1",
    "Status": "open",
    "Rule": {
        "Id": "fakeRuleId-66",
        "Severity": "critical",
        "Description": "A fake rule about speed",
        "$metadata": {
            "$type": "Rule;v1",
            "$uri": "/v1/rules/fakeRuleId-66"
        }
    },
    "ETag": "\"2b0046ba-0000-0000-0000-597fb85b0000\"",
    "$metadata": {
        "$type": "Alarms;v1",
        "$uri": "/v1/alarms/3b86f221-ebf0-4ada-98fb-a718e8213096"
    }
}
```

Acknowledge alarm
=================

* Visibility: public
* Authentication: requires Admin

Request:
```
PATCH /v1/alarms/{id}
```
```json
{
    "Status": "acknowledged"
}
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
// full alarm object
```

Close alarm
===========

* Visibility: public
* Authentication: requires Admin

Request:
```
PATCH /v1/alarms/{id}
```
```json
{
    "Status": "closed"
}
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
// full alarm object
```

Re-open alarm
=============

* Visibility: public
* Authentication: requires Admin

Request:
```
PATCH /v1/alarms/{id}
```
```json
{
    "Status": "open"
}
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
// full alarm object
```

Get list of alarms aggregated by rule
=====================================

* Visibility: public
* Authentication: requires Viewer|Admin

Request:
```
GET /v1/alarmsbyrule?from={time}&to={time}&order={order}&skip={count}&limit={count}&devices={list of IDs}
```

Query parameters:

| Name    | Type      | Example     | Description | 
|---------|-----------|-------------|-------------|
| from    | datetime* | NOW-PT24H   | The start of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| to      | datetime* | NOW         | The end of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| order   | string    | desc        | Whether to sort the result from the oldest (asc) or the most recent (desc) |
| skip    | int       | 0           | How many records to skip, used to paginate through the global list of alarms|
| limit   | int       | 50          | How many records to return, used to paginate through the global list of alarms |
| devices | list*     | id1,id6,xyz | A filter used to request alarms for specific devices |

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```
{
    "Items": [
        {
            "Count": 212,
            "Status": "open",
            "Created": "2017-08-08T18:27:51+00:00",
            "Rule": {
                "Id": "fakeRuleId-1234",
                "Severity": "critical",
                "Description": "A fake rule for temperature",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-1234"
                }
            }
        },
        {
            "Count": 649,
            "Status": "open",
            "Created": "2017-08-08T18:27:51+00:00",
            "Rule": {
                "Id": "fakeRuleId-66",
                "Severity": "critical",
                "Description": "A fake rule about speed",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-66"
                }
            }
        }
    ],
    "$metadata": {
        "$type": "AlarmsByRule;v1",
        "$uri": "/v1/alarmsbyrule"
    }
}
```

Get list of alarms generated by a rule
======================================

* Visibility: public
* Authentication: requires Viewer|Admin

Request:
```
GET /v1/alarmsbyrule/{id}?from={time}&to={time}&order={order}&skip={count}&limit={count}&devices={list of IDs}
```

Query parameters:

| Name    | Type      | Example     | Description | 
|---------|-----------|-------------|-------------|
| from    | datetime* | NOW-PT24H   | The start of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| to      | datetime* | NOW         | The end of the time window for the query. ISO8601 format or "NOW-{ISO 8601 duration}" |
| order   | string    | desc        | Whether to sort the result from the oldest (asc) or the most recent (desc) |
| skip    | int       | 0           | How many records to skip, used to paginate through the global list of alarms |
| limit   | int       | 50          | How many records to return, used to paginate through the global list of alarms |
| devices | list*     | id1,id6,xyz | A filter used to request alarms for specific devices |

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
    "Items": [
        {
            "Id": "1a470c79-dd2f-4a21-baf7-a1ceedcc91f4",
            "DateCreated": "2017-08-04T17:34:25+00:00",
            "DateModified": "2017-08-04T17:34:25+00:00",
            "Description": "Temperature too high: 50.5049337425758",
            "DeviceId": "Simulated.Chiller.1",
            "Status": "open",
            "Rule": {
                "Id": "fakeRuleId-1234",
                "Severity": "critical",
                "Description": "A fake rule for temperature",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-1234"
                }
            },
            "ETag": "\"2b005eba-0000-0000-0000-597fb95a0000\"",
            "$metadata": {
                "$type": "Alarms;v1",
                "$uri": "/v1/alarms/1a470c79-dd2f-4a21-baf7-a1ceedcc91f4"
            }
        },
        {
            "Id": "3bb4ab0d-bd52-4c22-bc2b-87b414b24afe",
            "DateCreated": "2017-08-04T17:34:25+00:00",
            "DateModified": "2017-08-04T17:34:25+00:00",
            "Description": "Temperature too high: 20.5175393333275",
            "DeviceId": "Simulated.Chiller.0",
            "Status": "open",
            "Rule": {
                "Id": "fakeRuleId-1234",
                "Severity": "critical",
                "Description": "A fake rule for temperature",
                "$metadata": {
                    "$type": "Rule;v1",
                    "$uri": "/v1/rules/fakeRuleId-1234"
                }
            },
            "ETag": "\"2b005fba-0000-0000-0000-597fb95a0000\"",
            "$metadata": {
                "$type": "Alarms;v1",
                "$uri": "/v1/alarms/3bb4ab0d-bd52-4c22-bc2b-87b414b24afe"
            }
        }
    ],
    "$metadata": {
        "$type": "AlarmsBy;v1",
        "$uri": "/v1/alarmsbyrule"
    }
}
```