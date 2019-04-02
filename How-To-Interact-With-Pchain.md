When you start a Pchain node in your servers,you need to interact with Pchain node.

There are two ways to interact with Pchain node.

### Interact Pchain Network With RPC([CLI Wiki page](https://github.com/pchain-org/pchain/wiki/Command-Line-Options))

As a developer, sooner rather than later you'll want to start interacting with pchain 
network via your own programs and not manually through the console. To aid this, Pchain has built-in
support for a JSON-RPC based APIs [standard APIs](https://github.com/pchain-org/pchain/wiki/JSON-RPC)

HTTP based JSON-RPC API options:

  * `--rpc` Enable the HTTP-RPC server
  * `--rpcaddr` HTTP-RPC server listening interface (default: "localhost",Do not set `0.0.0.0`,it is very dangerous.)
  * `--rpcport` HTTP-RPC server listening port (default: 6969)
  * `--rpcapi` API's offered over the HTTP-RPC interface (default: "eth,net,web3",other APIs,"admin,chain, debug,del,miner,personal,tdm,txpool")
  * `--rpccorsdomain` Comma separated list of domains from which to accept cross origin requests (browser enforced)
  * `--rpcvhosts value`      Comma separated list of virtual hostnames from which to accept requests (server enforced). Accepts '*' wildcard. (default: "localhost")

You'll need to use your own programming environments' capabilities (libraries, tools, etc) to connect
via HTTP to a Pchain node configured with the above flags and you'll need to speak [JSON-RPC](https://github.com/pchain-org/pchain/wiki/JSON-RPC)
on all transports. You can reuse the same connection for multiple requests!

When you launch pchain network,you need to add the options '--rpc'.
```shell
$ pchain --rpc --rpcapi "db,eth,net,web3,admin,tdm,miner,personal,chain,txpool" 
```
If you are running Pchain testnet ,please add options '--testnet'

Default JSON-RPC URL:

|  Chain Name |Chain Id | URL |
|:--------|-------|:------------:|
|  Main Chain| pchain |  http://localhost:6969/pchain | 
|  Child Chain 1 | child_0 |  http://localhost:6969/child_0 | 
|  Your chain| yourChainId |  http://localhost:6969/yourChainId | 


### Interact Pchain Network With IPC
After you launch pchain network

```shell
$ pchain attach <datadir>/pchain.ipc   // If you run pchain with '--testnet', pchain attach <datadir>/testnet/pchain.ipc 

Welcome to the Pchain JavaScript console!

instance: pchain/darwin-amd64/go1.11.4
coinbase: 0x06cd108ab24d663e465089846cdc9c587960cfb6
at block: 0 (Thu, 01 Jan 1970 08:00:00 CST)
datadir: /Users/skykingit/Library/Pchain
modules: admin:1.0 chain:1.0 debug:1.0 del:1.0 eth:1.0 miner:1.0 personal:1.0 rpc:1.0 tdm:1.0 txpool:1.0 web3:1.0
>   //use pweb3 Javascript API
```

More APIs,please read [pweb3 Javascript API](https://github.com/pchain-org/pweb3/wiki/JavaScript-API)

| Platform | Default Datadir Directory |
|:-------|:--------|
| Linux | ~/.pchain |
| Mac | ~/Library/Pchain|
| Windows | %APPDATA%\Pchain|

### If you are running Pchain testnet with the command option '--testnet'
 **The datadir is <Default_Datadir>/testnet**


