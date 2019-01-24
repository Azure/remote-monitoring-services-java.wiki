
# Get all device group definitions

`GET /v1/devicegroups`

**Response**

Returns 200 OK and the group definitions:
```
{
  "items“: [
    {
      "id": ...
      "displayName": ...
      "conditions": [
        {
          "key": ...
          "operator": ...
          "value": ...
        },
        ...
      ],
      "etag": ...,
      "$metadata": {
        "$type": "DeviceGroup;1",
	"$url": "/v1/devicegroups/{id}"
      }
    },
    ...
  ],
  "$metadata": {
    "$type": "DeviceGroupList;1",
    "$url": "/v1/devicesgroups"
  }
}
```

# Get single device group definition

`GET /v1/devicegroups/{id}`

**Response**

Returns 200 OK and the definition object
```
{
  "id": ...
  "displayName": ...
  "conditions": [
    {
      "key": ...
      "operator": ...
      "value": ...
    },
    ...
  ],
  "etag": ....,
  "$metadata": {
    "$type": "DeviceGroup;1",
    "$url": "/v1/devicegroups/{id}"
  }
}
```

_Note: Currently, `conditions` is an array of comparison expressions. It may be extended to other formats later, such as a plain SQL condition, like `tags.location = 'beijing'`_

The `operator` field could be one of strings below: `EQ`, `NE`, `LT`, `GT`, `LE`, `GE`, `IN`

_Note: actual symbols (such as `<=`) were not used here to avoid any potential escaping efforts_

The `value` field could be any primitive type: `string`, `number`, `Boolean`, or array of primitive type (only for operator `IN`)

If the given group ID does not exist, it returns 404 NotFound

# Add single device group definition

`POST /v1/devicegroups`

The request body should be definition object contains only `displayName` and `conditions`:
```
{
  "displayName": ...
  "conditions": [
    {
      "key": ...
      "operator": ...
      "value": ...
    },
    ...
  ]
}
```

**Response**

Returns 200 OK and the new definition object, with auto generated `id`

# Update single device group definition

`PUT /v1/devicegroups/{id}`

The request body should be the definition object with `etag`:
```
{
  "displayName": ...
  "conditions": [
    {
      "key": ...
      "operator": ...
      "value": ...
    },
    ...
  ],
  "etag": ...
}
```

**Response**

If the given group ID does not exist, it returns 404 NotFound.
If the etag does not match existing one, it returns 409 Conflict.
Otherwise, it returns 200 OK and updated definition object.

# Delete device group

`DELETE /v1/devicegroups/{id}`

**Response**

It always return 200 OK
