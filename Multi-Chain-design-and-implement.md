Multi-Chain contains one Main chain and multiple Child chains.

Main includes the following functions:

1, create one child chain

2, query for child chain

3, save the block-digest of child chain

4, token-related features

Child Chain include the following functions(total functions of one PoS normal block-chain):

1, deploy smart contract

2, RPC

************************************************************************************
主链子链 - RPC
************************************************************************************

**a) CreateChildChain(from common.Address, chainId string, minValidators uint16, minDepositAmount *hexutil.Big, startBlock, endBlock uint64, gas, gasPrice *hexutil.Big)**

Param: 

  from common.Address           // Address from the request

  chainId string                // Request Child Chain ID

  minValidators uint16          // Minimum Validators of the new Child Chain 

  minDepositAmount *hexutil.Big // Minimum Deposit PAI of the new Child Chain

  startBlock, endBlock uint64   // Start/End Block height for launch child chain

  gas, gasPrice *hexutil.Big    // gas limit and gas price from the request


imp:

        申请创建子链，将申请信息保存至ChainInfo DB

validate:

	child chain id 是否已经被使用

 	from 地址是否为主链中当前epoch的validator

 	minValidators 是否小于官方指定的最小Validator数量

 	minDepositAmount 是否小于官方指定的最小抵押金额

 	startBlock 必须小于 endBlock

 	endBlock 必须大于当前最新的区块高度

Sample Request: 

curl -X POST \
  http://localhost:8545/pchain \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"chain_createChildChain","params":["0xa349d8a4e35f0c922377168daae653b5c9f1d370","pchain-child-8", 1, "0x152D02C7E14AF6800000", 50,10000],"id":1}'


**b) JoinChildChain(from common.Address, chainId string)**

imp:

	对于其他节点来说，根据数据中相应的信息创建子链目录，然后chainMgr载入


**c) LeaveChildChain(from common.Address, chainId string)** (TBD)

imp：

	对于其他节点来说，chainMgr停止该链运行，删除子链目录，在数据库中对该子链做停止标记


**d) QueryChildChain(chainId string)**  (TBD)

imp:

	查询特定/所有的子链信息


**e) DepositInMainChain**

imp:

	用户在主链上向一条子链抵押资金；与DepositInChildChain()一起使用

**f) DepositInChildChain**

imp:

	用户在子链上提取在主链上向该条子链抵押的资金；与DepositInMainChain()一起使用
	
**g) WithdrawFromChildChain**

imp:

	用户从子链上提取资金回主链；与WithdrawFromMainChain()一起使用

**h) WithdrawFromMainChain**

imp:

	用户在主链上提取从子链上提取的资金；与WithdrawFromChildChain()一起使用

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
