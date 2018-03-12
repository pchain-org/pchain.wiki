**Pending List**

1，(p *StateProcessor) Process()，在追赶验证Block时调用了 ApplyTransactionEx，需要考虑对Validator激励分配是否正确。需要适配接管Ethereum原始的AccumulateRewards()函数


**Done List**

1，execBlockOnProxyApp()函数中，循环调用了异步方法proxyAppConn.DeliverTxAsync(tx)，这个可能会引起tx的乱序执行，从而产生最终状态数据的不一致。需要改成同步方法proxyAppConn.DeliverTxSync(tx)并验证。
