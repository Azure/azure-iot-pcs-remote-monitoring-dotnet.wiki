
Note: only one simulation can be created, and cannot be modified. See the [simulation API specs](https://github.com/Azure/device-simulation-dotnet/wiki).

1. Get the list of available device types:
    `GET {Simulation API}/v1/devicetypes`
    ```
    Content-Type: application/json; charset=utf-8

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
    Content-Type: application/json; charset=utf-8

    {
        name
        description
        icon as base64
    }
    ```
5. Create the simulation
    `POST {Simulation API}/v1/simulations`
    ```
    Content-Type: application/json; charset=utf-8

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
    Content-Type: application/json; charset=utf-8
    
    { "Enabled": true }
    ```