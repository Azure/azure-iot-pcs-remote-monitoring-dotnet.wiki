To show the open alerts in the user interface, the client will probably show them in pages, starting from the most recent one. To retrieve all the alerts regardless of the device, the UI invokes the Telemetry web service without passing a list of devices. On the other hand, it's also possible to request alerts for a list of devices, using the same syntax used to retrieve telemetry.

## Retrieve all the non-closed alerts

In this example, the UI retrieves the 10 most recent alerts. If there are more alerts, the $metadata field will contain a link to the next page.

### Request

Request with GET:

```
GET {Device Telemetry endpoint}/alerts?from={time}&to={time}&order=desc&limit=10&status=!closed
```

Request with POST:

```
POST {Device Telemetry endpoint}/alerts-query
Content-Type: application/json; charset=utf-8

{
    From: {time}
    To: {time}
    Order: desc
    Limit: 10
    Status: !closed
}
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Count: ...
    Alerts: [
        {
            deviceid
            time
            description
            status (open | acknowledged | closed)
            $metadata
        },
        {
            deviceid
            time
            description
            status (open | acknowledged | closed)
            $metadata
        },
        ...
    ],
    $metadata
}
```
