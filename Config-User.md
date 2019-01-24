
# Get individual user settings

`GET /v1/user-settings/{id}`

**Response**

Returns 200 OK and user settings. The default setting is empty

# Set individual user settings

`PUT /v1/user-settings/{id}`

The request body could be any JSON object

**Response**

Returns 200 OK and the new user setting object
