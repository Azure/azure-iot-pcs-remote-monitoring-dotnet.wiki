![](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/wiki/piecharts.png)

[Hui]
This is query the percentage of devices according to a given twin property. 
For example:
For reported.factory: there are 8 of them from "factory1", 5 from "factory2", 1 from "factory3".

```
GET {IoT Hub manager endpoint}/devices/statictics?query={query}&groupby=reported.factory

response:
[
  {
     groupbyValues= [{reported.factory:"factory1"}]
     devicecount = 8
  },
  {
     groupbyValues= [{reported.factory:"factory2"}]
     devicecount = 5
  },
  {
     groupbyValues= [{reported.factory:"factory3"}]
     devicecount = 1
  }
]

```


[/Hui]

# Step 1: Get the list of devices

The user selects a device group, which implicitly defines the query to use to fetch the list of devices. See the Config UI API for more information.

### Request

```
GET {IoT Hub manager endpoint}/devices?query={query}
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Count: ...
    Items: [
        { device }
        { device }
        { device }
        ...
    ]
    "$metadata": {
        $type: DevicesList;1
        $uri: {IoT Hub manager endpoint}/devices?query={query}
    }
}
```

Note that the content of the response might change over time, for instance when devices are added or removed, and when device properties change. For instance a query like "all devices with firmware 1.2" would return a different list over time. The UI decides whether to cache and reuse the query result, or whether to repeat the query to refresh the response.

## Step 2: Calculate pie chart data

The pie chart represents data about a specific property, e.g. "firmware version", which might have multiple values.

The UI application loops through the devices, looking for the "firmware version" property, and counts the distinct values (= number of slices) and the the occurrences of each distinct value (= size of each slice).