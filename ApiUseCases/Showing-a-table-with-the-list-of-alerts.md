![](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/wiki/alarmstable.png)

_[Hui]_
This table need the aggregated number, not individual alert. We should support this to reduce unnecessary content come to client.

```
GET {Device Telemetry endpoint}/alerts/statistics?from=NOW-PT24H&to=NOW
Content-Type: application/json; charset=utf-8

response:
{
    {
       status: "Open"
       alertRuleId: 0001
       descrption: "Temperature > 60"
       devicecount: 2
       lastalerttime: "6/27/2017 13:10"
       detailurl: {how to get the alarms based on status/ruleId/time}
    },
    {
       status: "Open"
       alertRuleId: 0002
       descrption: "Temperature > 90"
       devicecount: 1
       lastalerttime: "6/27/2017 13:10"
       detailurl: {how to get the alarms based on status/ruleId/time}
    },
    {
       status: "Closed"
       alertRuleId: 0001
       descrption: "Temperature > 60"
       deviceCount: 2
       lastalerttime: "6/27/2017 13:10"
       detailurl: {how to get the alarms based on status/ruleId/time}
    }
    ...
}

```

_[/Hui]_

How to get all the alerts for the past 24 hours, for a given group of devices.

It's also possible to get all the alerts, skipping step one below, and removing the `devices` filter in step two.

## Step 1: Get the list of devices

The user selects a device group, which implicitly define the query to use to fetch the list of devices. See the Config UI API for more information.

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

## Step 2: Get the list of alerts for the past 24 hours

### Request

Request with GET:

```
GET {Device Telemetry endpoint}/alerts?from=NOW-PT24H&to=NOW&order=desc&devices=id1,id2,id3,...
```

Request with POST:

```
POST {Device Telemetry endpoint}/alerts-query
Content-Type: application/json; charset=utf-8

{
    From: {NOW-PT24H}
    To: {NOW}
    Order: desc
    Devices: [ "id1", "id2", "id3", ..., "id 1000" ]
}
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Count: ...
    Items: [
        {
            deviceid, time, description, status, etc.
            $metadata
        },
        {
            deviceid, time, description, status, etc.
            $metadata
        },
        {
            deviceid, time, description, status, etc.
            $metadata
        },
        ...
    ]
    "$metadata": {
        $type: AlertsList;1
        $uri: ...
    }
}
```