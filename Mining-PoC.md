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

[ click to see editable version ![sequencediagram.org](https://user-images.githubusercontent.com/12720209/48078040-00b08c80-e1e9-11e8-9259-aa18922d1066.png)](http://sequencediagram.org/index.html#initialData=title%20Unlimited%20Generic%20Session%0A%0Aparticipant%20Hub%20%23lightblue%0Aparticipant%20Provider%20%23lightgreen%0Alifelinecolor%20Hub%20%23blue%0Alifelinecolor%20Provider%20%23green%0Alifelinecolor%20Binaries_Server%20%23orange%20%0A%0Anote%20over%20Binaries_Server%3Amight%20be%20the%20Hub%20itself%0A%0AHub-%3EProvider%3ACreateSession(HostDirect%2C%20Image%2C%20name%2C%20tags%2C%20note)%0A%0Aactivate%20Provider%20%23lightgreen%0Agroup%20%23orange%20provisioning%20%5Bonly%20when%20provider%20don't%20have%20specified%20img%5D%0A%0AProvider--%3E%3EBinaries_Server%3A%20HTTP%20GET%20URL_Location%0AProvider%20(1)%3C%3C--Binaries_Server%3A%20HTTP%20200%20OK%0Aspace%20-1%0Adestroysilent%20Binaries_Server%0Aend%0A%0AProvider-%3EHub%3AOK%3A%20session_id%0Adeactivate%20Provider%0Aspace%202%0A%0A%0Agroup%20%23green%20async%20processing%0A%0AHub-%3EProvider%3A%20SessionUpdate(session_id%2C%20commands%5B%2B%2Bstart%2B%2B(...)%5D)%0Aactivate%20Provider%20%23green%0A%0AProvider-%3EHub%3A%20OK%3A%20child_id%0Aspace%0A%0Agroup%20%23yellow%20optional%20status%20check%0AHub-%3EProvider%3ASessionStatus(session_id)%0AProvider-%3EHub%3A%20OK%3A%20children%5B%5D%0Aend%0A%0Aspace%0AHub-%3EProvider%3ASessionUpdate(session_id%2C%20commands%5B%2B%2Bstop%2B%2B(...)%5D)%0AProvider-%3EHub%3A%20OK%0Adeactivate%20Provider%0A%0Aend%0A%0A%0Agroup%20%23violet%20sync%20processing%0A%0AHub-%3EProvider%3A%20SessionUpdate(session_id%2C%20commands%5B%2B%2Bexec%2B%2B(...)%5D)%0Aactivate%20Provider%20%23green%0Aspace%202%0AProvider-%3EHub%3A%20OK%3A%20child_id%0A%0Adeactivate%20Provider%0A%0Aend%0A%0A%0Aspace%20%0AHub-%3EProvider%3AGetSessions()%0Aactivate%20Provider%20%23lightgreen%0AProvider-%3EHub%3A%20OK%3A%20sessions%5B%5D%0Adeactivate%20Provider%0A%0Aspace%202%0AHub-%3EProvider%3ADestroySession(session_id)%0Aactivate%20Provider%20%23red%0AProvider-%3EHub%3A%20OK%0Adeactivate%20Provider%0A)

