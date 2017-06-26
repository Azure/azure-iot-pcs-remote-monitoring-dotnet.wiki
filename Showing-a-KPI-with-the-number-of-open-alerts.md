1. Get the list of alerts from the Device Telemetry API
    `GET {Device Telemetry API}/v1/alerts?status=!closed&limit=0&totalcount=y`
    ```
    {
        Count: 0
        TotalCount: ...
        Alerts: []
        $metadata
    }
    ```
2. Use the TotalCount property