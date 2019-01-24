# Get whole solution settings

`GET /v1/solution-settings/theme`

**Response**

Returns 200 OK and the solution setting object

The default setting object is:
```
{
  "name": "My Solution",
  "description": "My Solution Description"
}
```

# Set whole solution settings

`PUT /v1/solution-settings/theme`

The request body could be any JSON object

**Response**

Returns 200 OK and the new solution setting object

# Get the solution logo

`GET /v1/solution-settings/logo`

**Response**

Returns 200 OK and the image binary, with header `content-type`

If no customer logo uploaded to given slot, it returns the default logo

# Upload the solution logo

`PUT /v1/solution-settings/logo`

The request body should be the image binary. Service will save the image and header `content-type` to storage, and return them for later GET request.

**Response**

Returns 200 OK and the upload logo image, with header "content-type"

# Get individual user settings

`GET /v1/user-settings/{id}`

**Response**

Returns 200 OK and user settings. The default setting is empty

# Set individual user settings

`PUT /v1/user-settings/{id}`

The request body could be any JSON object

**Response**

Returns 200 OK and the new user setting object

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

# Get a list of actions settings

The list of configuration settings for all action types.

The ApplicationPermissionsAssigned attribute indicates whether or not the application has
been given "Contributor" permissions in order to make management API calls. If the application
does not have "Contributor" permissions, then users will need to check on resources manually from
the Azure portal. This can happen when the user deploying the application does not have "Owner"
permissions in order to assign the application the necessry permissions.

Request:
```
GET /v1/solution-settings/actions
```

Response:
```
200 OK
Content-Type: application/json
```
```json
{
    "Items": [
        {
            "Type": "Email",
            "Settings": {
                "IsEnabled": false,
                "ApplicationPermissionsAssigned": false,
                "Office365ConnectorUrl": "https://portal.azure.com/#@{tenant}/resource/subscriptions/{subscription}/resourceGroups/{resource-group}/providers/Microsoft.Web/connections/office365-connector/edit"
            }
        }
    ],
    "$metadata": {
        "$type": "ActionSettingsList;1",
        "$url": "/v1/solution-settings/actions"
    }
}
```