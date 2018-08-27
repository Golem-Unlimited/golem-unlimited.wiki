First use case for Unlimited will be Monero mining.

Initially only on Ubuntu CPU. Maybe GPU. 

Here are initial features overview:

# Common
* [ ] identity:
  * [x] generating
  * [ ] serde
* [ ] protocol (json)
* [ ] communication (web socket)
* [x] config file reader

# Requestor (Hub) specific
* [ ] UI (simple web)
  * [ ] providers list
  * [ ] monero start on selected provider host 
* [ ] miner binaries server (web)

# Provider specific
* [ ] miner biaries preparation
* [ ] provisioning
* [ ] host direct execution
  * [ ] start 
  * [ ] stop

# Details

## Protocol

Requestor is initiating all interactions. Provider is passive.

![change pipes(|) to \n and paste @ sequencediagram.org : title Generic Unlimited Session||lifelinecolor Requestor #blue|lifelinecolor Provider #green|lifelinecolor URL_Host #orange||Requestor->Provider:createSession(HostDirect, ImageId,...)||activate Provider #green|group #orange optional provisioning [only when provider does not have image with given ImageId cached]||Provider-->Requestor: queryImage(ImageId)||Requestor-->Provider: URL||Provider-->>URL_Host: HTTP GET URL_Location|Provider (1)<<--URL_Host: HTTP 200 OK||end||Provider->Requestor: created: session_id|deactivate Provider||space 3||Requestor->Provider: modifySession(sess_id, ...)||Provider->Requestor:OK|space 3||||group #green actual mining |Requestor->Provider:start(session_id)|activate Provider #green|Provider->Requestor:OK||Requestor->Provider:stop(session_id)|Provider->Requestor:OK|deactivate Provider|end||Requestor->Provider:destroy(session_id)|Provider->Requestor:OK|](https://user-images.githubusercontent.com/12720209/44675767-b913c480-aa31-11e8-9658-156b502b2092.png)

