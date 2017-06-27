The UI gets the list of groups from the UI Configuration API.
Each group has an ID, a Name and a Query used to retrieve devices.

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
    $metadata
}
```