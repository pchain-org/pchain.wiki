
Multi-Chain contain one main chain and multi side chains.

main includes the following functions:

1, create one side chain

2, query for side chain

3, save the block-digest of side chain

4, token-related features

side chain include the following functions(total functions of one POS normal block-chain):

1, deploy smart contract

2, RPC

************************************************************************************
主链子链 - RPC
************************************************************************************

**a) CreateChildChain(from common.Address, chainId string)**

imp:

        对于创建者来说，直接创建目录，然后chainMgr

        对于其他节点来说，只将子链信息记入数据库


validate:

	chain id 是否已经存在

 	from 地址是否为主链中当前epoch的validator

**b) JoinChildChain(from common.Address, chainId string)**

imp:

	对于其他节点来说，根据数据中相应的信息创建子链目录，然后chainMgr载入


**c) LeaveChildChain(from common.Address, chainId string)**

imp：

	对于其他节点来说，chainMgr停止该链运行，删除子链目录，在数据库中对该子链做停止标记


**d) QueryChildChain(chainId string)**

imp:

	查询特定/所有的子链信息


**e) DepositChildChain**

imp:

	deposit时，无论是创建子链，或者在子链上消费，由chainMgr做中介

	
**f) WithdrawChildChain**

	withdraw时，由chainMgr做中介，退还资金给用户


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
