We are slowly building out handy APIs for integration.


## Get Current Snapshot

Returns the current text snapshot available

### Authentication
Requires password/session if logged in, otherwise none (default)

### URL
`GET api/{uuid}/snapshot/current`

| Parameter      | Type | Description | Required |
| ----------- | ----------- |----------- |----------- |
| `uuid`      | string       | UUID of the watch | required |

### Response

`text/plain` of the snapshot