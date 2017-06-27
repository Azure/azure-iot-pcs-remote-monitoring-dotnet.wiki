1. Get the devices from IoT Hub Manager, passing a query based on the property
    `GET {IoT Hub manager endpoint}/devices?query={query}`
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
    Notes: the list is paginated, so the client might have to send multiple requests
2. Client side, loop through the devices to detect the slices and the size of each slice