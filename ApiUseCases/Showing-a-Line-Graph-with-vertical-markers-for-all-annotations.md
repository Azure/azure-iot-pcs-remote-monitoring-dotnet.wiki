Annotations include all events, e.g. alerts, operational actions, business events.

See the previous use case to fetch the device telemetry, and add the following steps.

1. Get the list of alerts from the Device Telemetry API:
    `GET {Device Telemetry endpoint}/annotations?from={time}&to={time}&limit={how many}&devices=id1,id2,id3,...`
    ```
    Content-Type: application/json; charset=utf-8
    
    {
        Count: ...
        Annotations: [
            {
                type (e.g. alert, operation, business, etc.)
                deviceid
                time
                description
                status (meaningful only for alerts)
                $metadata
            },
            ...
        ],
        $metadata
    }
    ```
2. Use the data to add vertical lines on the Line Graph