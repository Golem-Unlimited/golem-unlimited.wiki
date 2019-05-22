# API Used by Golem Unlimited Provider UI

## New API

### Setting and Getting Node Permissions

`GET /nodes/{nodeId}` - returns node permission status (true/false). If nodeId == "auto", return true if auto is enabled.

`PUT /nodes/{nodeId}` - allow connections to the node (or turns on auto mode) and save hub information; body must contain host_name (e.g. myhub) and address (e.g. 127.0.0.1:61622). If nodeId == "auto", then allow connections from all hubs.

`DELETE /nodes/{nodeId}` - deny connections to the node. If nodeId == "auto", then deny connections from unknown hubs.

###### TODO: Not Implemented Yet

`GET /nodes` - returns nodes that are allowed to connect and auto/manual status: { "mode": "auto"/"manual", "allow": [ "0x123...", ...] }

`POST /nodes` - sets permissions, body as in GET /nodes

### Getting Saved Nodes

`GET /nodes?saved` - returns a JSON list of saved hubs (fields: address, host_name, node_id)

### Listing LAN Nodes

`GET /lan/list` - returns all hubs in the local network

## Existing API

`GET /connections/mode/auto?save=1`

`GET /connections/mode/manual?save=1`

`GET /connections/connect?save=1`

`GET /connections/disconnect?save=1`
