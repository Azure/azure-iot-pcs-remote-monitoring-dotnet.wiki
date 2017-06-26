The UI gets the list of groups from the UI Configuration API:

### Request

```
GET {ConfigUI}/v1/device-groups
```

### Response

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