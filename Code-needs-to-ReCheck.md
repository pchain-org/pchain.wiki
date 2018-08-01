**Pending List**

1，(p *StateProcessor) Process()，在追赶验证Block时调用了 ApplyTransactionEx，需要考虑对Validator激励分配是否正确。需要适配接管Ethereum原始的AccumulateRewards()函数

2，可执行文件应该改为pchain。

3，将Token名称由ETH改为PCH

4，在由tendermint主动向ethereum发起交易时，添加私钥签名

5，tendermint增加了ExtraData部分，需要在block中增加相应的Header来记录hash

6, "DepositInChildChain"类型的tx无法通过PreCheck

7, 关于跨链交易的gasLimit/gasPrice: 所有的手续费得在第一个rpc里面扣除，因为发送第二个rpc（"DepositInChildChain"/"WithdrawFromMainChain"）时，余额可能不足


**Done List**

1，execBlockOnProxyApp()函数中，循环调用了异步方法proxyAppConn.DeliverTxAsync(tx)，这个可能会引起tx的乱序执行，从而产生最终状态数据的不一致。需要改成同步方法proxyAppConn.DeliverTxSync(tx)并验证。

2，geth account命令恢复。
