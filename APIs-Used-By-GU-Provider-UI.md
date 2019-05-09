# API Used by Golem Unlimited Provider UI

## New API

### Setting and Getting Node Permissions

`GET /nodes` - returns nodes that are allowed to connect and auto/manual status: { "mode": "auto"/"manual", "allow": [ "0x123...", ...] }

`POST /nodes` - sets permissions, body as in GET /nodes

`PUT /nodes/{nodeId}` - allow connections to the node (or turns on auto mode) and save hub information; body must contain host_name (e.g. myhub) and address (e.g. 127.0.0.1:61622).

`DELETE /nodes/{nodeId}` - deny connections to the node.

`GET /nodes?saved` - returns a JSON list of saved hubs (fields: address, host_name, node_id)

### Getting Saved Nodes

`GET /saved` - returns a JSON list of saved hubs (fields: address, host_name, node_id)

## Existing API

`GET /connections/mode/auto?save=1`

`GET /connections/mode/manual?save=1`

`GET /connections/connect?save=1`

`GET /connections/disconnect?save=1`
