First use case for Unlimited will be Monero mining.

Initially only on Ubuntu CPU. Maybe GPU. 

Here are initial features overview:

# Common
* [x] identity:
  * [x] generating
  * [x] serde
  * [x] sign/verify
  * [x] en-/decrypt
* [x] protocol (json)
* [x] communication (web socket)
* [x] config file reader

# Requestor (Hub) specific
* [ ] UI (simple web)
  * [x] providers list
  * [ ] monero start on selected provider host 
* [ ] miner binaries server (web)

# Provider specific
* [x] miner binaries preparation
  * [x] xmr-stack for Monero https://github.com/golemfactory/golem-unlimited/releases
  * [x] ethminer for Ethereum https://github.com/ethereum-mining/ethminer/releases/latest
* [x] provisioning
* [x] host direct execution
  * [x] create session
    * [x] download
      * [ ] support HTTP redirects 
    * [ ] use cache
    * [x] untgz
    * [ ] remove dirs in case of failure
  * [x] exec sync
  * [x] start async
  * [x] stop
  * [x] get sessions
  * [ ] add tags
  * [ ] transmit file
  * [ ] destroy session

# Details

## Protocol

Requestor is initiating all interactions. Provider is passive.

![change pipes(|) to \n and paste @ sequencediagram.org : title Unlimited Generic Session||participant Requestor #lightblue|participant Provider #lightgreen|lifelinecolor Requestor #blue|lifelinecolor Provider #green|lifelinecolor Binaries_Server #orange ||note over Binaries_Server:might be the Requestor itself||Requestor->Provider:createSession(HostDirect, ImageId,...)||activate Provider #green|group #orange provisioning [only when provider does not have image with given ImageId cached]||Provider-->Requestor: queryImage(ImageId)|||Requestor-->Provider: URL to Binaries_Server|Provider-->>Binaries_Server: HTTP GET URL_Location|Provider (1)<<--Binaries_Server: HTTP 200 OK|space -1|destroysilent Binaries_Server|end||deactivate Provider||Provider->Requestor:OK: session_id|space 2||Requestor->Provider: modifySession(sess_id, ...)||Provider->Requestor: OK|space 2||||group #green actual processing|Requestor->Provider:start(session_id)|activate Provider #green|Provider->Requestor: OK|space|group #yellow optional status check|Requestor->Provider:stats(session_id)|Provider->Requestor: OK: task specific data (json)|end|space|Requestor->Provider:stop(session_id)|Provider->Requestor: OK|deactivate Provider||end|Requestor->Provider:destroy(session_id)|Provider->Requestor: OK|](https://user-images.githubusercontent.com/12720209/44677756-07779200-aa37-11e8-84bf-5d71d0c0910d.png)

