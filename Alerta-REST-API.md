# Alerta REST API

The Alerta REST API supports the HTTP methods `GET`, `PUT`, `POST`, and `DELETE` (or `POST` with posted data of `{ _method: delete }`). 

### Get an alert
`GET /alerta/api/v1/alerts/alert/{id}`

**Input**

**Response**

### Get a list of alerts
`GET /alerta/api/v1/alerts?{}`

### Create an alert
`POST /alerta/api/v1/alerts/alert.json`

**Input**
```json
{ 'insert post data here': True }
```

**Response**
```json
{ alert data }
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

