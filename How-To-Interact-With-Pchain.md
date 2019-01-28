When you start a Pchain node in your servers,you need to interact with Pchain node.

There are two ways to interact with Pchain node.

### interfacing Pchain nodes with RPC([CLI Wiki page](https://github.com/pchain-org/pchain/wiki/Command-Line-Options))

As a developer, sooner rather than later you'll want to start interacting with pchain 
network via your own programs and not manually through the console. To aid this, Pchain has built-in
support for a JSON-RPC based APIs ([standard APIs](https://github.com/pchain-org/pchain/wiki/JSON-RPC)

HTTP based JSON-RPC API options:

  * `--rpc` Enable the HTTP-RPC server
  * `--rpcaddr` HTTP-RPC server listening interface (default: "localhost",Do not set `0.0.0.0`,it is very dangerous.)
  * `--rpcport` HTTP-RPC server listening port (default: 6969)
  * `--rpcapi` API's offered over the HTTP-RPC interface (default: "eth,net,web3")
  * `--rpccorsdomain` Comma separated list of domains from which to accept cross origin requests (browser enforced)

You'll need to use your own programming environments' capabilities (libraries, tools, etc) to connect
via HTTP to a Pchain node configured with the above flags and you'll need to speak [JSON-RPC](https://www.jsonrpc.org/specification)
on all transports. You can reuse the same connection for multiple requests!

When you launch pchain network,you need to add the options '--rpc'.
```
pchain --rpc 
```

### interfacing Pchain nodes with IPC
After you launch pchain network

```
pchain attach <datadir>/pchain.ipc
```
the default data directory (~/.pchain on Linux)

For '--testnet' the data directory (~/.pchain/testnet on Linux)

