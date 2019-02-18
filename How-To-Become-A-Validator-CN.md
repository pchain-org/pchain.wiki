Pchain是一个基于PDBFT共识协议的区块链系统,为了系统的安全性考虑,我们需要定期更新Validators.

EPOCH是Validator的更新周期,主网大约30天，测试网48小时.

您可以通过投票成为validator,投票被分为两个阶段: Vote and Reveal Vote.

EPOCH 阶段| 操作
----------|-----
75%~85% | Vote
85%~95% | Reveal Vote
95%~100% | Rotation in order and determine the Validators for next Epoch

| 平台 | 默认数据目录 |
|:-------|:--------|
| Linux | ~/.pchain |
| Mac | ~/Library/Pchain|
| Windows | %APPDATA%\Pchain|

## 生成一个新的账户来接收PDBFT奖励

```shell
$ pchain account new --keystore <Default_Datadir>/testnet/keystore
```


## 生成 PDBFT priv_validator.json(用于参与共识. 如果您已经有此文件,请跳过)
```
$ pchain gen_priv_validator YourRewardAddress --datadir <Default_Datadir>/testnet
```

运行此命令后,您会得到一个文件'priv_validator.json'，此文件在 <Default_Datadir>/testnet 目录 (Linux的默认目录 ~/.pchain)
```json
{
  "address": "06CD108AB24D663E465089846CDC9C587960CFB6",  //Your PDBFT Reward Address,you can change it
  "consensus_priv_key": [
    4,
    "4A91B8C5868788FF0F7C2B779C144B2E95CC9AF1B00B49278576AC2F3E19D744"
  ],
  "consensus_pub_key": [
    4,
    "35F78038D5EBFA286D319EBEA3FD68C5A011696EE43EF5B7153CFDDEB7DE71BA4FC7D881382614D01B8169FB227AF7AB19B01A677A0349AE5B9D03F84CE6D2B06D53C596A7DB73485ACE3780283FE96B2CD90830C1422051B5D889E10FAEBBE96DC5F133A2E7ADD3554C3FA04BB1FE763826AD17CDB7171A3B9D4ABE24139E31"
  ]
}
```

更多细节关于 'priv_validator.json',请阅读 [PDBFT-Consensus-JSON](https://github.com/pchain-org/pchain/wiki/PDBFT-Consensus-JSON)

## 启动Pchain测试网时,添加选项'--mine'

在您执行如下命令之前,您必须完成以上两步:
 1. [生成一个新的账户来接收PDBFT奖励](https://github.com/pchain-org/pchain/wiki/How-To-Become-A-Validator-CN#%E7%94%9F%E6%88%90%E4%B8%80%E4%B8%AA%E6%96%B0%E7%9A%84%E8%B4%A6%E6%88%B7%E6%9D%A5%E6%8E%A5%E6%94%B6pdbft%E5%A5%96%E5%8A%B1)
 2. [生成 PDBFT priv_validator.json](https://github.com/pchain-org/pchain/wiki/How-To-Become-A-Validator-CN/_edit#%E7%94%9F%E6%88%90-pdbft-priv_validatorjson%E7%94%A8%E4%BA%8E%E5%8F%82%E4%B8%8E%E5%85%B1%E8%AF%86-%E5%A6%82%E6%9E%9C%E6%82%A8%E5%B7%B2%E7%BB%8F%E6%9C%89%E6%AD%A4%E6%96%87%E4%BB%B6%E8%AF%B7%E8%B7%B3%E8%BF%87)

```
$ pchain --testnet --mine
```
您可以通过添加选项'--datadir',来设置您的自定义数据文件夹. 此时您需要改变本页命令中的Default_Datadir为您的自定义文件夹.

## 选择一种方式与Pchain进行交互(RPC Or IPC)
请您阅读 [How To Interact With Pchain](https://github.com/pchain-org/pchain/wiki/How-To-Interact-With-Pchain-CN)

推荐使用IPC
```
$pchain attach <datadir>/pchain.ipc // If you run pchain with '--testnet', pchain attach <datadir>/testnet/pchain.ipc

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

您可以获得如下EPOCH详情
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

## 为下一个EPOCH Vote (vote_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= vote_end_block)
通过RPC为下一个EPOCH Vote [tdm_votenextepoch](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_votenextepoch)

通过IPC为下一个EPOCH Vote [tdm.voteNextepoch](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmvotenextepoch)

提示:如果您的账户是锁定的,您需要[解锁您的账户](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

```javascript
IPC Console
>var from = "0xFD6AA07FF92907886B10B8E8863DDF8BA1902109";
>var voteHash = "0xa394508546db4256283598119da9638fdb62655572722c6e2abea5f150512f2d";
>tdm.voteNextEpoch(from,voteHash);
>0xab258f6c0d3cbcf1e8b2735033045147e23db1577917cc6f0c95ee9747aaffcf
```

您可以查看您的交易状态通过[getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)


## 为下一个EPOCH Reveal Vote (reveal_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= reveal_end_block)
通过RPC为下一个EPOCH Reveal Vote [tdm_revealvote](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_revealvote)

通过IPC为下一个EPOCH Reveal Vote [tdm.revealVote](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmrevealvote)

提示:如果您的账户是锁定的,您需要[解锁您的账户](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

```javascript
IPC Console
>var from = "0xB3544059698177F14968D29A25AFD0D6D65F4534";
>var pubkey = "04A77BB50F7D3993CC6485CAABF8FE1980EDAAE88635A1FCB6EFE577D4C10166F0BA4D9C1AC53461FE3332292DDC8594C92E0E4D2C0CEEE0F74D8D67ACD8E391B1";
>var amount = "0x152D02C7E14AF6800000";
>var salt = "salt":
>var signature = "0x6e5ea219800849592e67f76d45742a29c42a20b0b9d853facf32ac788591869e3db50a10770d88b93f24d2f6efed8acd220bce6442db7a2fbadfdada2d2cde73";
>tdm.revealVote(from,voteHash);
>0xab258f6c0d3cbcf1e8b2735033045147e23db1577917cc6f0c95ee9747aaffcf
```

您可以查看您的交易状态通过[getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)

## 获取下一个Epoch的Validators(reveal_end_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= end_block)

您可以获取下一个EPOCH的Validators,以此来检查您是否成为了Validator.

Get By RPC [tdm_getnextepochvalidators](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getnextepochvalidators)

Get By IPC [tdm.getNextEpochValidators](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmgetcurrentepochnumber)

```javascript
IPC Console
>tdm.getNextEpochValidators();
```


