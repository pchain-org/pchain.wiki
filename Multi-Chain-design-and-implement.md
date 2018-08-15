Multi-Chain contains one Main chain and multiple Child chains.

Main Chain includes the following functions:

1, Create one child chain

2, Join the child chain

3, query for child chain (TBD)

4, save the block-digest of child chain

5, token-related features (TBD)

Child Chain includes the following functions(total functions of one PoS normal block-chain):

1, deploy smart contract

2, RPC

************************************************************************************
Main/Child Chain - RPC
************************************************************************************

**a) CreateChildChain(from common.Address, chainId string, minValidators uint16, minDepositAmount \*hexutil.Big, startBlock, endBlock uint64, gas, gasPrice \*hexutil.Big)**

Param: 

        from common.Address           // Address from the request

        chainId string                // Request Child Chain ID

        minValidators uint16          // Minimum Validators of the new Child Chain 

        minDepositAmount *hexutil.Big // Minimum Deposit PAI of the new Child Chain

        startBlock, endBlock uint64   // Start/End Block height for launch child chain

        gas, gasPrice *hexutil.Big    // (Optional) gas limit and gas price from the request


imp:

        Send an application of Child Chain Creation, save the application into the ChainInfo DB

validate:

        child chain id hasn't been used

        minValidators must greater or equal than the official validator count

        minDepositAmount must greater or equal than the official deposit amount

        startBlock must less than endBlock

        endBlock must greater than the current block height

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_createChildChain","params":["0xa349d8a4e35f0c922377168daae653b5c9f1d370","pchain-child-8", 1, "0x152D02C7E14AF6800000", 50,10000],"id":1}'


**b) JoinChildChain(from common.Address, pubkey string, chainId string, depositAmount \*hexutil.Big, gas, gasPrice \*hexutil.Big)**

Param: 

        from common.Address           // Address from the request

        pubkey string                 // Public Key from the request

        chainId string                // Joined Child Chain ID

        depositAmount *hexutil.Big    // Amount of the Deposit PAI to join the Child Chain

        gas, gasPrice *hexutil.Big    // (Optional) gas limit and gas price from the request

imp:

        Send a request to Join the child chain, save the Join Application into the ChainInfo DB, after the blockchain match the criteria of the child chain, chainMgr will load the Child Chain Data from ChainInfo DB then start it

validate:

        pubkey and from must be match

        chainId has been applied

        the balance of from account has sufficient depositAmount

        user has already joined the child chain

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_joinChildChain","params":["0xa349d8a4e35f0c922377168daae653b5c9f1d370","04A77BB50F7D3993CC6485CAABF8FE1980EDAAE88635A1FCB6EFE577D4C10166F0BA4D9C1AC53461FE3332292DDC8594C92E0E4D2C0CEEE0F74D8D67ACD8E391B1", "pchain-child-8", "0x152D02C7E14AF6800000"],"id":1}'

**c) LeaveChildChain(from common.Address, chainId string)** (TBD)

imp：

	对于其他节点来说，chainMgr停止该链运行，删除子链目录，在数据库中对该子链做停止标记


**d) QueryChildChain(chainId string)**  (TBD)

imp:

	查询特定/所有的子链信息


**e) DepositInMainChain**

Param: 

        from common.Address           // Account

        chainId string                // Child Chain ID

        amount *hexutil.Big           // Amount of PAI to Deposit

        gas, gasPrice *hexutil.Big    // (Optional) gas limit and gas price


imp:

        Mortgage funds to a child chain from the main chain. Should be used with DepositInChildChain()

validate:

        child chain must be running

        the account must have enough balance

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_depositInMainChain","params":["0xB3544059698177F14968D29A25AFD0D6D65F4534", "pchain_child_0", "0xA968163F0A57B4000000", "0x5208", "0xBA43B7400"],"id":1}'



**f) DepositInChildChain**

Param: 

        from common.Address           // Account

        txHash common.Hash            // Tx Hash from the DepositInMainChain() rpc call

imp:

        Deposit the funds that are mortgaged on the main chain to the child chain. Should be used with DepositInMainChain()

validate:

        txHash must be valid on the main chain

        txHash never used before

        from/chainId must match

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_depositInChildChain","params"["0xB3544059698177F14968D29A25AFD0D6D65F4534", "0x31d6fe38869272a821ac7a2b3b00aba9cb486f02cc570895f8f5d2dea8f7b5dc"],"id":1}'


	
**g) WithdrawFromChildChain**

Param: 

        from common.Address           // Account

        amount *hexutil.Big           // Amount of PAI to Withdraw

        gas, gasPrice *hexutil.Big    // (Optional) gas limit and gas price

imp:

        Mortgage funds from child chain to the main chain. Should be used with WithdrawFromMainChain()

validate:

        the account must have enough balance

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_withdrawFromChildChain","params"["0xB3544059698177F14968D29A25AFD0D6D65F4534", "0x3F870857A3E0E3800000"],"id":1}'



**h) WithdrawFromMainChain**

Param: 

        from common.Address           // Account

        chainId string                // Child Chain ID

        txHash common.Hash            // Tx Hash from the WithdrawFromChildChain() rpc call

imp:

        Apply the funds that are mortgaged on child chain to the main chain. Should be used with WithdrawFromChildChain()

validate:

        txHash must be valid on child chain

        txHash never used before

        from/chainId must match

Sample Request: 

        curl -X POST \
          http://localhost:8545/pchain \
          -H 'Content-Type: application/json' \
          -d '{"jsonrpc":"2.0","method":"chain_withdrawFromMainChain","params":["0xB3544059698177F14968D29A25AFD0D6D65F4534", "pchain_child_0", "0x6ff2ac4bb53ef7907bef3219eb3f2684b66df8a22048a80270960f9671ed0007"],"id":1}'

	

上链

chainMgr的数据考虑上主链，也采用merkletree的结构

************************************************************************************
主链子链 - 通讯方式
************************************************************************************
* 同步方式：

1，静态数据查询 - 例如chain Id，以及相对静态的数据validator

2，动态数据查询 - 例如账户余额，每个block都可能变动

* 异步方式：

3，执行语句 - 例如发送交易
