# Alerta REST API

The Alerta REST API supports the HTTP methods `GET`, `PUT`, `POST`, and `DELETE` (or `POST` with posted data of `{ _method: delete }`). 

HTTP GET to retreive alert from database:
`GET /alerta/api/v1/alerts/alert/{id}`

## POST /alerta/api/v1/alerts/alert.json
Submits an alert to the alerta message bus.

Resource URL
http://monitoring.guprod.gnl/alerta/api/v1/alerts/alert.json

Parameters

{ alert data }

## GET /alerta/api/v1/alerts/alert/{id}

## PUT /alerta/api/v1/alerts/alert/{id}
{modified alert}

## DELETE /alerta/api/v1/alerts/alert/{id}
## POST /alerta/api/v1/alerts/alert/{id}
{ "_method": "delete" }

## GET /alerta/api/v1/alerts?{}

## Example 1

