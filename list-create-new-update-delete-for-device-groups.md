[Hui]
### list
same

### create
```
PUT {UI Config endpoint}/device-groups
Content-Type: application/json; charset=utf-8
{
  name:"factory1"
  query:"select * from devices where reported.factory='factory1'"
}

Response is the object same as element in below response.
```

### update
```
POST {UI Config endpoint}/device-groups/{deviceGroupId}
Content-Type: application/json; charset=utf-8
{
  name:"factory1"
  query:"select * from devices where reported.factory='factory1' and reported.factory='factory1-1'"
}

Response is the object same as element in below response.
```

### delete
```
DELETE {UI Config endpoint}/device-groups/{deviceGroupId}
```

[/Hui]

The UI gets the list of groups from the UI Configuration API.
Each group has an ID, a Name and a Query needed to retrieve devices from IoT Hub Manager.

### Request

```
GET {UI Config endpoint}/device-groups
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Count: ...
    Items: [
        {
            id
            name
            query
            $metadata
        },
        {
            id
            name
            query
            $metadata
        },
        ...
    ],
    "$metadata": {
        $type: DeviceGroupsList;1
        $uri: ...
    }
}
```