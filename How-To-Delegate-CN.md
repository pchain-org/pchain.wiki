Pchain是一个基于PDBFT共识协议的区块链系统,为了系统的安全性考虑,我们需要定期更新Validators.

EPOCH是Validator的更新周期,主网大约30天，测试网48小时.

您可以委托您的余额给某个Candidate.

EPOCH 阶段| 操作
----------|-----
0%~75% | delegate, cancelDelegate
75%~100% | 进制操作

## 选择一种方式与Pchain进行交互(RPC Or IPC)
请您阅读 [How To Interact With Pchain](https://github.com/pchain-org/pchain/wiki/How-To-Interact-With-Pchain-CN)

推荐使用IPC
```
$pchain attach <datadir>/pchain.ipc

Welcome to the Pchain JavaScript console!

instance: pchain/darwin-amd64/go1.11.4
coinbase: 0x06cd108ab24d663e465089846cdc9c587960cfb6
at block: 0 (Thu, 01 Jan 1970 08:00:00 CST)
datadir: /Users/skykingit/Library/Pchain
modules: admin:1.0 chain:1.0 debug:1.0 del:1.0 eth:1.0 miner:1.0 personal:1.0 rpc:1.0 tdm:1.0 txpool:1.0 web3:1.0
>   //use pweb3 Javascript API
```

[pweb3 Javascript API](https://github.com/pchain-org/pweb3/wiki/JavaScript-API)


## 获得当前Epoch详情
通过RPC获得当前Epoch详情[tdm_getEpoch(currentEpochNumber)](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getepoch)

通过IPC获得当前Epoch详情[tdm.getEpoch(currentEpochNumber)](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmgetepoch)

you can get the Epoch Details
```javascript
IPC Console
>var currentRpochNumber = tdm.getCurrentEpochNumber();
>tdm.getEpoch(currentRpochNumber);
{
  end_block: 328584,
  end_time: "0001-01-01T00:00:00Z",
  number: 1,
  reveal_end_block: 320794,
  reveal_start_block: 305217,
  reward_per_block: 1330744769484664000,
  start_block: 172801,
  start_time: "2019-01-24T08:08:20.97Z",
  status: 3,
  validators: [{
      address: "0x8f014d412022c8b7558adce1932bf02aa33f0183",
      public_key: "53E8D63D3904F32EED8D6FE9CCDF4601E7223200334301BAD321139EB2EE13B313B3E4A126844A6C917FA6207D16CC2F049B6C0E163C6685F8AF758D5DDF39706F837CE1E93FDFF65DF6B4225F76CE196499D659333C0D28357CE7327EA7CFDE8D3EED91CCDDC77C1EFAAC9E59BD85B46DA1F8A0803019934D359FEC0E5FEB29",
      voting_power: 2.6912897304777747e+23
  }],
  vote_end_block: 305216,
  vote_start_block: 289639
}
```

## 委托您的余额给下一个EPOCH的Candidate(start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= vote_start_block)

通过RPC委托您的余额给下一个EPOCH的Candidate [del_delegate](https://github.com/pchain-org/pchain/wiki/JSON-RPC#del_delegate)

通过IPC委托您的余额给下一个EPOCH的Candidate [del.delegate](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3deldelegate)

提示:如果您的账户是锁定的,您需要[解锁您的账户](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

```javascript
IPC Console
>var from = "0xB3544059698177F14968D29A25AFD0D6D65F4534";
>var candidate = "0xB3544059698177F14968D29A25AFD0D6D65F4537";
>var amount = "0x152D02C7E14AF6800000";
>var gasPrice = null:
>del.delegate(from,candidate,amount,gasPrice);
>0xab258f6c0d3cbcf1e8b2735033045147e23db1577917cc6f0c95ee9747aaffcf
```

您可以查看您的交易状态通过 [getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)


## 取消您的委托(start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= vote_start_block)

通过RPC取消您的委托 [del_canceldelegate](https://github.com/pchain-org/pchain/wiki/JSON-RPC#del_canceldelegate)

通过IPC取消您的委托 [del.canceldelegate](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3delcanceldelegate)

提示:如果您的账户是锁定的,您需要[解锁您的账户](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

```javascript
IPC Console
>var from = "0xB3544059698177F14968D29A25AFD0D6D65F4534";
>var candidate = "0xB3544059698177F14968D29A25AFD0D6D65F4537";
>var amount = "0x152D02C7E14AF6800000";
>var gasPrice = null:
>del.cancelDelegate(from,candidate,amount,gasPrice);
>0xab258f6c0d3cbcf1e8b2735033045147e23db1577917cc6f0c95ee9747aaffcf
```

您可以查看您的交易状态通过 [getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)

如果您想成为一个candidate委托您的余额给某个candidate,请阅读[如何委托]
If you want to be a candidate,read [How To Become A Candidate](https://github.com/pchain-org/pchain/wiki/How-to-Become-a-Candidate)








