Showing devices on a Map
========================

* Device list is provided by the IoT Hub Manager API
* Device data, including (geo)location, is provided by the Device Telemetry API

Steps:

1. The user selects a group, which provides a query
2. The UI sends the query to IoT Hub Manager to get a list of devices:
    Request:
    `GET {IoT Hub manager}/v1/devices?query={query}`
    Response:
    ```
    {
        Count: ...,
        Items: [
            { device }, { device }, { device }, ...
        ],
        $metadata
    }
    ```
    Note: the query needs to be repeated to discover new devices matching the query
3. For a given period, the UI gets the telemetry from the Device Telemetry API. Each telemetry record includes the location, which is just a value like any other. Some devices might not provide a location, in which case a map doesn't show them. If the list of devices is short, use GET, otherwise use POST (see "Fetching a list" paragraph at the top of this doc)
    Request with GET:
    `GET {Device Telemetry API}/v1/messages?from={time}&to={time}&limit=1&devices=id1,id2,id3,...`
    Request with POST:
    `POST {Device Telemetry API}/v1/messages-query`
    ```
    {
        From: {time}
        To: {time}
        Limit: 1
        Devices: [ "id1", "id2", "id3", ..., "id 1000" ]
    }
    ```
    Response:
    ```
    {
        Devices: [
            {
                deviceid
                Count: 1
                Records: [
                    {
                        time
                        value 1
                    },
                    ...
                ]
                $metadata
            },
            ...
        ],
        $metadata
    }
    ```
    Notes:
    * sampling is used to limit the size of the response, for example to return only 1 value per minute
    * the list is ordered by time, ascending
    * the position, color and the size of the marker on the map depends on the telemetry values. For example, the size of the dot could depend on the temperature value, or the number of people in a building, etc. It doesn't have to be correlated to an alert.