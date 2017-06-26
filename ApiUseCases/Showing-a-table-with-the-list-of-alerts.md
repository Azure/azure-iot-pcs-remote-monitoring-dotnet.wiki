Server-side sorting by time is not supported, so the client gets all the alerts in ascending order, and usese in-client ordering and pagination.

Get the list of alerts from the Device Telemetry API
`GET {Device Telemetry API}/v1/alerts?from=NOW-PT24H&to=NOW&devices=id1,id2,id3,...`
```
Content-Type: application/json; charset=utf-8

{
    Count: ...
    Alerts: [
        {
            deviceid
            time
            description
            status (open, acknowledged, closed)
            $metadata
        },
        ...
    ],
    $metadata
}
```