# Alerta REST API

The Alerta REST API is how the alert console interfaces with the alert database. It can also be used by any system that can make an HTTP request to get a list of alerts, create, modify or delete alerts. The API supports the HTTP methods `GET`, `PUT`, `POST`, and `DELETE` (or `POST` with posted data of `{ _method: delete }`).

**NOTE: Currently there is no authentication. Web server basic authentication can be used if required.**

## Get an alert
`GET /alerta/api/v1/alerts/alert/{id}`

### Request
```json
Nothing
```

### Response
```json
{
    "response": {
        "alert": {
            "id": "9350eee8-7649-43b0-ae02-d69ffeadec31",
            ...
        }, 
        "localTime": "2012-06-27T15:11:38", 
        "status": "ok", 
        "time": "0.000", 
        "total": 1
    }
}
```

### Example

`curl 'http://monitoring.guprod.gnl/alerta/api/v1/alerts/alert/9350eee8-7649-43b0-ae02-d69ffeadec31' | python -mjson.tool`

## Get a list of alerts
`GET /alerta/api/v1/alerts?{}`

### Request
```json
Nothing
```

### Response
```json
{
    "response": {
        "alerts": [
            {
                "alertDetails": [
                    {
                       "id": "ffeab578-37c9-4023-970d-491dbb7c469b", 
                        ...
                    }, 
                    {
                        "id": "4f914ae5-a591-4c77-b32a-33058775f565", 
                        ...
                    }
                ], 
                "severityCounts": {
                    "critical": 0, 
                    "debug": 0, 
                    "inform": 0, 
                    "major": 1, 
                    "minor": 0, 
                    "normal": 1, 
                    "warning": 0
                }
            }
        ], 
        "localTime": "2012-06-27T15:34:27", 
        "status": "ok", 
        "time": "0.016", 
        "total": 2
    }
}
```

### Example

`curl 'http://monitoring.guprod.gnl/alerta/api/v1/alerts?environment=PROD'`

## Create an alert
`POST /alerta/api/v1/alerts/alert.json`

**Input**
```json
{
    "correlatedEvents": [
        "event1", 
        "event2"
    ], 
    "createTime": "2012-06-27T14:55:07.196Z", 
    "event": "event1", 
    "environment": "REL", 
    "group": "group", 
    "origin": "curl/myhost", 
    "resource": "res1", 
    "service": "R1", 
    "severity": "MAJOR", 
    "severityCode": 2, 
    "summary": "REL - MAJOR event1 is val100 on R1 res1", 
    "tags": [
        "tag1", 
        "tag=2"
    ], 
    "text": "text message goes here", 
    "thresholdInfo": "n/a", 
    "type": "apiAlert", 
    "value": "val100", 
}
```

### Response
```json
{
    "response": {
        "id": "82171a5a-cb72-47d9-92fc-3d7048a92e2c", 
        "localTime": "2012-06-27T15:50:54", 
        "status": "ok", 
        "time": "0.006"
    }
}
```

### Example
`curl -XPOST http://monitoring.gudev.gnl/alerta/api/v1/alerts/alert.json -d`  
```json
{  
    "resource": "host5",  
    "event": "HostAvail",  
    "group": "Network",  
    "value": "Down",  
    "severity": "Critical",  
    "environment": "REL",  
    "service": "SharedSvcs",  
    "tags": [  
        "location=London",  
        "region=EU"  
    ],  
    "text": "Host is not responding to ping"  
}
```

### Update an alert
`PUT /alerta/api/v1/alerts/alert/{id}`
{modified alert}

### Delete an alert
`DELETE /alerta/api/v1/alerts/alert/{id}`

`POST /alerta/api/v1/alerts/alert/{id}`
```json
{ "_method": "delete" }
```
 
### Example 1
