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
* [x] UI (simple web)
  * [x] providers list
  * [x] monero start on selected provider host 
* [x] miner binaries server (web)

# Provider specific
* [x] miner binaries preparation
  * [x] xmr-stack for Monero https://github.com/golemfactory/golem-unlimited/releases
  * [x] ethminer for Ethereum https://github.com/ethereum-mining/ethminer/releases/latest
* [x] provisioning
* [x] host direct execution
  * [x] create session
    * [x] download
      * [ ] support HTTP redirects 
    * [x] use cache
    * [x] untgz
    * [x] remove dirs in case of failure
  * [x] exec sync
  * [x] start async
  * [x] stop
  * [x] get sessions
  * [x] add tags
  * [ ] transmit file
  * [x] destroy session

# Details

## Protocol

Hub is initiating all interactions. Provider is passive.

![change pipes(|) to \n and paste @ sequencediagram.org : title Unlimited Generic Session||participant Hub #lightblue|participant Provider #lightgreen|lifelinecolor Hub #blue|lifelinecolor Provider #green|lifelinecolor Binaries_Server #orange ||note over Binaries_Server:might be the Hub itself||Hub->Provider:CreateSession(HostDirect, Image, name, tags, note)||activate Provider #lightgreen|group #orange provisioning [only when provider don't have specified img]||Provider-->>Binaries_Server: HTTP GET URL_Location|Provider (1)<<--Binaries_Server: HTTP 200 OK|space -1|destroysilent Binaries_Server|end||Provider->Hub:OK: session_id|deactivate Provider|space 2|||group #green async processing||Hub->Provider: SessionUpdate(session_id, commands[++start++(...)])|activate Provider #green||Provider->Hub: OK: child_id|space||group #yellow optional status check|Hub->Provider:SessionStatus(session_id)|Provider->Hub: OK: children[]|end||space|Hub->Provider:SessionUpdate(session_id, commands[++stop++(...)])|Provider->Hub: OK|deactivate Provider||end|||group #violet sync processing||Hub->Provider: SessionUpdate(session_id, commands[++exec++(...)])|activate Provider #green|space 2|Provider->Hub: OK: child_id||deactivate Provider||end|||space |Hub->Provider:GetSessions()|activate Provider #lightgreen|Provider->Hub: OK: sessions[]|deactivate Provider||space 2|Hub->Provider:DestroySession(session_id)|activate Provider #red|Provider->Hub: OK|deactivate Provider|](https://user-images.githubusercontent.com/12720209/48078040-00b08c80-e1e9-11e8-9259-aa18922d1066.png)

