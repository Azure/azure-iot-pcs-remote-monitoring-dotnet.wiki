See "[Showing devices on a Map](Showing-devices-on-a-Map)" to see how to put devices on a map, and add the following steps.

## Step 1: Get the list of alerts

Get the list of alerts from the Device Telemetry API.

### Request

Request with GET:

```
GET {Device Telemetry endpoint}/alerts?from={time}&to={time}&order=desc&limit=1&devices=id1,id2,id3,...&status=!closed
```

Request with POST:

```
POST {Device Telemetry endpoint}/alerts-query
Content-Type: application/json; charset=utf-8

{
    From: {time}
    To: {time}
    Order: desc
    Limit: 1
    Devices: [ "id 1", "id 2", ..., "id 3" ]
    Status: !closed
}
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Devices: [
        {
            deviceid
            Count: 1
            Alerts: [
                {
                    deviceid, time, description, status, etc.
                    $metadata
                },
                ...
            ]
        },
        ...
    ],
    $metadata
}
```

Notes:
* Available `status` filters: "open", "acknowledged", "closed", "!closed", "!open"
* The alert returned is the most recent (because of order=desc query option)
* A client should request the Total Count only to customize the marker accordingly

## Step 2: Use the data to color the markers

Use the data to color the markers in the map, e.g. Red when status="open", Yellow when status=acknowledged".
Use the alert data to show a popup on mouse over.
