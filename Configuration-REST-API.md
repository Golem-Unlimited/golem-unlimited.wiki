# API Used by Golem Unlimited Provider UI

## New API

### Setting and Getting Node Permissions

`GET /{node_id_or_auto}` - returns true or false for a given node (auto = check if auto is enabled)

`PUT /{node_id_or_auto}` - allow connections to the node (or turns on auto mode) and saves to the saved list

`DELETE /{node_id_or_auto}` - deny connections to the node

### Getting Saved Nodes

`GET /saved` - returns a JSON list of 

## Existing API

`GET /connections/mode/auto?save=1`

`GET /connections/mode/manual?save=1`

`GET /connections/connect?save=1`

`GET /connections/disconnect?save=1`
