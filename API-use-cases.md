Showing a drop down with the list of available groups
=====================================================

The UI gets the list of groups from the UI Configuration API:

Request:
`GET {ConfigUI}/v1/device-groups`

Response:
```
{
    Count: 3
    Items: [
        {
            id: guid
            name: US
            query: ....
            $metadata: ...
        },
        {
            id: guid
            name: Europe
            query: ....
            $metadata: ...
        },
        {
            id: guid
            name: Asia
            query: ....
            $metadata: ...
        }
    ],
    $metadata
}
```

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
    `GET {Device Telemetry API}/v1/records?from={time}&to={time}&limit=1&devices=id1,id2,id3,...`
    Request with POST:
    `POST {Device Telemetry API}/v1/records-query`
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

Coloring markers on a Map using alerts data
===========================================

See the previous use case to fetch the position, and add the following steps.

1. Get the list of alerts from the Device Telemetry API:
    Request with GET:
    `GET {Device Telemetry API}/v1/alerts?from={time}&to={time}&limit=1&devices=id1,id2,id3,...&status=!closed`
    Request with POST:
    `POST {Device Telemetry API}/v1/alerts`
    ```
    {
        From: {time}
        To: {time}
        Limit: 1
        Devices: [ "id 1", "id 2", ..., "id 3" ]
        Status: !closed
    }
    ```
    ```
    {
        Devices: [
            {
                deviceid
                Count: 1
                Alerts: [
                    {
                        deviceid
                        time
                        description
                        status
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
    * Available status filters: "open", "acknowledged", "closed", "!closed", "!open"
    * The alert returned is the first, not the most recent
    * Request the total count only if you want to customize the marker accordingly
2. Use the data to color the markers in the map, e.g. Red when status="open", Yellow when status=acknowledged"

Creating a Line Graph showing device telemetry
==============================================

1. The user selects a group, which provides a query
2. The UI sends the query to IoT Hub Manager to get a list of devices:
    `GET {IoT Hub manager}/v1/devices?query={query}`
    ```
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
    {
        From: {time}
        To: {time}
        Sampling: {duration}
        Devices: [ "id1", "id2", "id3", ..., "id 1000" ]
    }
    ```
    Response:
    ```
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

Showing in a Line Graph vertical markers for all annotations (alerts + operational + business events)
=====================================================================================================

See the previous use case to fetch the device telemetry, and add the following steps.

1. Get the list of alerts from the Device Telemetry API:
    `GET {Device Telemetry API}/v1/annotations?from={time}&to={time}&limit={how many}&devices=id1,id2,id3,...`
    ```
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

Showing the list of alerts for the last 24 hours, from the most recent
======================================================================

Server-side sorting by time is not supported, so the client gets all the alerts in ascending order, and usese in-client ordering and pagination.

Get the list of alerts from the Device Telemetry API
`GET {Device Telemetry API}/v1/alerts?from=NOW-PT24H&to=NOW&devices=id1,id2,id3,...`
```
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

Showing all the open alerts, starting from the most recent
==========================================================

Server-side sorting by time is not supported, so the client gets all the alerts in ascending order, and usese in-client ordering and pagination.

Get the list of alarms from the Device Telemetry API
`GET {Device Telemetry API}/v1/alarms?status=!closed`
```
{
    Count: ...
    Alarms: [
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

Showing a KPI with the number of open alarms
============================================

1. Get the list of alerts from the Device Telemetry API
    `GET {Device Telemetry API}/v1/alarms?status=!closed&count=0&totalcount=y`
    ```
    {
        Count: 0
        TotalCount: ...
        Alerts: []
        $metadata
    }
    ```
2. Use the TotalCount property

Showing a Pie Chart based on device properties
==============================================

1. Get the devices from IoT Hub Manager, passing a query based on the property
    `GET {IoT Hub manager}/v1/devices?query={query}`
    ```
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

Customize the solution
======================

Note: only one simulation can be created, and cannot be modified. See the [simulation API specs](https://github.com/Azure/device-simulation-dotnet/wiki).

1. Get the list of available device types:
    `GET {Simulation API}/v1/devicetypes`
    ```
    {
        "Items": [
            {
                "Id": "11110000-1111-0000-0000-000011110000",
                "Name": "Elevator",
                "Description": "Simulated Elevator with floor number sensor"
                $metadata
            },
            {
                "Id": "22220000-2222-0000-0000-000022220000",
                "Name": "Chiller",
                "Description": "Simulated Chiller with temperature and humidity sensors",
                $metadata
            }
        ],
        $metadata
    }
    ```
2. Use the list of device types to prepare the UI Form
3. Allow the use to enter name, description, logo, select device types to simulation
4. To customize the PCS user interface
    `PUT {UI Config}/v1/ui-config`
    ```
    {
        name
        description
        icon as base64
    }
    ```
5. Create the simulation
    `POST {Simulation API}/v1/simulations`
    ```
    {
        "Enabled": true,
        "DeviceTypes": [
            {
                "Id": "11110000-1111-0000-0000-000011110000",
                "Count": 3
            },
            {
                "Id": "22220000-2222-0000-0000-000022220000",
                "Count": 1
            }
        ]
    }
    ```
    To create a standard simulation instead, use:
    `POST {Simulation API}/v1/simulations?template=default`
    ```
    { "Enabled": true }
    ```