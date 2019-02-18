当您在服务器运行了一个Pchain节点时，您需要与Pchain节点进行交互.

我们为您推荐两种交互方式.

### 通过RPC与Pchain交互([CLI Wiki page](https://github.com/pchain-org/pchain/wiki/Command-Line-Options))

作为一名开发者，您总是需要通过自己的代码与Pchain进行交互,不仅仅是通过控制台.为了满足这种需求,Pchain已经内置了基于JSON-RPC的APIs.[标准APIs](https://github.com/pchain-org/pchain/wiki/JSON-RPC)


基于JSON-RPC的API命令行选项:

  * `--rpc` 打开 HTTP-RPC server
  * `--rpcaddr` HTTP-RPC 服务监听地址(默认: "localhost",不要设置 `0.0.0.0`,此时任何人都可以访问您的RPC,这是非常危险的操作.)
  * `--rpcport` HTTP-RPC 服务监听端口(默认: 6969)
  * `--rpcapi`  HTTP-RPC 对外提供的API (默认: "eth,net,web3",其他的 APIs,"admin,chain, debug,del,miner,personal,tdm,txpool")
  * `--rpccorsdomain` 通过‘,’分开的域名列表，此时这些域名可以跨域访问(浏览器强制执行)

You'll need to use your own programming environments' capabilities (libraries, tools, etc) to connect
via HTTP to a Pchain node configured with the above flags and you'll need to speak [JSON-RPC](https://www.jsonrpc.org/specification)
on all transports. You can reuse the same connection for multiple requests!

当你启动Pchain时，需要添加选项'--rpc'.
```shell
$ pchain --rpc --rpcapi "db,eth,net,web3,admin,tdm,miner,personal,chain,txpool" 
```
如果您在运行Pchain测试网,请添加选项'--testnet'

默认 JSON-RPC URL:

|  Chain Name |Chain Id | URL |
|:--------|-------|:------------:|
|  Main Chain| pchain |  http://localhost:6969/pchain | 
|  Child Chain 1 | child_0 |  http://localhost:6969/child_0 | 
|  Your chain| yourChainId |  http://localhost:6969/yourChainId | 


### 通过IPC与Pchain进行交互
当您运行Pchain成功后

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

更多 APIs,请阅读 [pweb3 Javascript API](https://github.com/pchain-org/pweb3/wiki/JavaScript-API)

| 平台 | 默认数据目录 |
|:-------|:--------|
| Linux | ~/.pchain |
| Mac | ~/Library/Pchain|
| Windows | %APPDATA%\Pchain|

### 如果您运行pchain时,添加了选项‘--testnet’,此时您正在运行Pchain测试网.
 **数据目录是 <Default_Datadir>/testnet**


