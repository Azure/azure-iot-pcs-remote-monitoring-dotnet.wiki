1. Get the list of alerts from the Device Telemetry API
    `GET {Device Telemetry endpoint}/alerts?status=!closed&limit=0&totalcount=y`
    ```
    Content-Type: application/json; charset=utf-8
    
    {
        Count: 0
        TotalCount: ...
        Alerts: []
        $metadata
    }
    ```
2. Use the TotalCount property