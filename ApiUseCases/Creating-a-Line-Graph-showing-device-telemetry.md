1. The user selects a group, which provides a query
2. The UI sends the query to IoT Hub Manager to get a list of devices:
    `GET {IoT Hub manager}/v1/devices?query={query}`
    ```
    Content-Type: application/json; charset=utf-8

    {
        Count: 1000,
        Devices: [
            { device }, { device }, { device }, ...
        ],
        $metadata
    }
    ```
    Note: the query needs to be repeated to discover new devices matching the query
3. For each device, and for a given period, the UI gets the telemetry from the Device Telemetry API.
    Request with GET:
    `GET {Device Telemetry API}/v1/records?from={time}&to={time}&sampling={duration}&devices=id1,id2,id3,...`
    Request with POST:
    `POST {Device Telemetry API}/v1/records-query`
    ```
    Content-Type: application/json; charset=utf-8

    {
        From: {time}
        To: {time}
        Sampling: {duration}
        Devices: [ "id1", "id2", "id3", ..., "id 1000" ]
    }
    ```
    Response:
    ```
    Content-Type: application/json; charset=utf-8

    {
        Count: ...,
        Devices: [
            { device }, { device }, { device }, ...
        ],
        $metadata
    }
    ```
    Response:
    ```
    Content-Type: application/json; charset=utf-8
    
    {
        Devices: [
            {
                deviceid
                Count: ...
                Records: [
                    {
                        time
                        value 1
                        value 2
                        value N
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
    Note: the list is ordered by time, ascending