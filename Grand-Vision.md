# Kind of a grand vision

Golem Unlimited is a broadly understood Golem which can be run in a trusted environment (whatever the definition of a trusted environment is), possibly in a host-direct mode. The idea here is to make distributed infrastructure setup as easy as possible. 

There are a few flavors of Golem Unlimited

* Host direct mode in a secure cluster
    * Each computer can run an arbitrary computation
    * Each node in such cluster is available only to a specified node/set of nodes (e.g. a single gateway to the cluster that can dispatch tasks)
    * Each node in the cluster is used only as a trusted computation node which (no transaction framework, no reputation component, no need to verify results)
    * Two examples
        * Secure datacenter, where each computer is controlled by the owner 
        * Secure set of computers in a company (maybe even a collection of SBCs)
* Host direct mode in an open p2p environment
    * Extremely dangerous, but can make sense if basic trust constraints can be ensured (both regarding requestor and provider)
* P2P environment with constraints

# Examples

There are numerous examples of how such architecture can be utilized. Here are a few of them

* Cluster control center. A simple console or GUI app that can be used to configure the whole cluster. On a very low level, it can be as simple as choosing individual computers and running/killing processes
    * With such low-level architecture in place one can think of running optimized mining pool. Gateway node runs an app that decides which crypto is optimal to mine with specified setup (caps of each node are known) and dispatches mining tasks to the nodes according to some optimization function. This can be done automatically or even by a human operator (which means remotely killing and running mining processes) - pretty similar to a control hub monitoring remote VMs.
    * In addition, the gateway node may also decide to calculate golem tasks instead of mining tasks. The gateway node is responsible for monitoring prices and availability of golem tasks as well as prices of crypto that can be mined
    * The underlying cluster can even be used as a render farm
* Secure hardware
    * It can be either Golem Unlimited run on a node with enabled SGX
    * Or a node that is secured by design (such as a console - Xbox, PS and so on)
* Golem Unlimited as described above can be used to host
    * Sonm node
    * Iexec node
    * Which means that we could run both sonm/iexec node almost instantly had we implemented GU
* Regular Golem node connected to regular golem network on one side and Golem Unlimited cluster/clusters on the other side. This way golem gateway is seen by the golem network as a supercomputer with caps more or less equal to the cumulative caps of the GU clusters available to the gateway.
