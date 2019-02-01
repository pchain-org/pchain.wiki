Pchain implements a **javascript runtime environment** (JSRE) that can be used in either interactive (console) or non-interactive (script) mode.
 
Pchain's Javascript console exposes the full [pweb3 JavaScript Dapp API](https://github.com/pchain-org/pweb3/wiki/JavaScript-API) and the [admin API]().

## Interactive use: the JSRE REPL  Console

The `pchain CLI` executable `pchain` has a JavaScript console (a **Read, Evaluate & Print Loop** = REPL exposing the JSRE), which can be started with the `console` or `attach` subcommand. The `console` subcommands starts the pchain node and then opens the console. The `attach` subcommand will not start the pchain node but instead tries to open the console on a running geth instance.

    $ pchain console
    $ pchain attach

The attach node accepts an endpoint in case the geth node is running with a non default ipc endpoint or you would like to connect over the rpc interface.

    $ pchain attach ipc:/some/custom/path
    $ pchain attach http://191.168.1.1:6969

Note that by default the pchain node doesn't start the http  and not all functionality is provided over these interfaces due to security reasons. These defaults can be overridden when the `--rpcapi`  arguments when the pchain node is started, or with [admin.startRPC](admin_startRPC) and [admin.startWS](admin_startWS).

If you need log information, start with:

    $ pchain --verbosity 5 console 2>> /tmp/eth.log

Otherwise mute your logs, so that it does not pollute your console:

    $ pchain console 2>> /dev/null

or 

    $ pchain --verbosity 0 console

pchain has support to load custom JavaScript files into the console through the `--preload` argument. This can be used to load often used functions, setup web3 contract objects, or ...
```
pchain --preload "/my/scripts/folder/utils.js,/my/scripts/folder/contracts.js" console
```


## Non-interactive use: JSRE script mode

It's also possible to execute files to the JavaScript interpreter. The `console` and `attach` subcommand accept the `--exec` argument which is a javascript statement. 

    $ pchain --exec "eth.blockNumber" attach

This prints the current block number of a running pchain instance.

Or execute a local script with more complex statements on a remote node over http:

    $ pchain --exec 'loadScript("/tmp/checkbalances.js")' attach http://123.123.123.123:6969
    $ pchain --jspath "/tmp" --exec 'loadScript("checkbalances.js")' attach http://123.123.123.123:6969

Use the `--jspath <path/to/my/js/root>` to set a libdir for your js scripts. Parameters to `loadScript()` with no absolute path will be understood relative to this directory.

You can exit the console cleanly by typing `exit` or simply with `CTRL-C`.

## Caveat 

The pchain JSRE uses the [Otto JS VM](https://github.com/robertkrimen/otto) which has some limitations:

* "use strict" will parse, but does nothing.
* The regular expression engine (re2/regexp) is not fully compatible with the ECMA5 specification.

Note that the other known limitation of Otto (namely the lack of timers) is taken care of. Pchain JSRE implements both `setTimeout` and `setInterval`. In addition to this, the console provides `admin.sleep(seconds)` as well as a "blocktime sleep" method `admin.sleepBlocks(number)`. 

Since `pweb3.js` uses the [`bignumber.js`](https://github.com/MikeMcl/bignumber.js) library (MIT Expat Licence), it is also autoloded.

## Timers

In addition to the full functionality of JS (as per ECMA5), the pchain JSRE is augmented with various timers. It implements `setInterval`, `clearInterval`, `setTimeout`, `clearTimeout` you may be used to using in browser windows. It also provides implementation for `admin.sleep(seconds)` and a block based timer, `admin.sleepBlocks(n)` which sleeps till the number of new blocks added is equal to or greater than `n`, think "wait for n confirmations". 

# Management APIs

Beside the official [DApp API](https://github.com/pchain-org/pchain/wiki/JSON-RPC) interface the pchain node has support for additional management API's. These API's are offered using [JSON-RPC](http://www.jsonrpc.org/specification) and follow the same conventions as used in the DApp API. The pchain package comes with a console client which has support for all additional API's.

[The management API has its own wiki page](https://github.com/pchain-org/pchain/wiki/Management-APIs).
