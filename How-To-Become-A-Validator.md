Pchain is a blockchain system based on the PDBFT consensus mechanism, which requires regular replacement of Validators to ensure system security.

EPOCH is the update cycle of the Validator, which is about 30 days on mainnet, 48 hours on Testnet.

To become a Pchain's validator, you can participate by voting. The voting is divided into two phases: Vote and Reveal Vote.

EPOCH Phase| Operation
----------|-----
75%~85% | Vote
85%~95% | Reveal Vote
95%~100% | Rotation in order and determine the Validators for next Epoch

| Platform | Default Datadir Directory |
|:-------|:--------|
| Linux | ~/.pchain |
| Mac | ~/Library/Pchain|
| Windows | %APPDATA%\Pchain|

## Generate A New Account For PDBFT Reward

```shell
$ pchain account new --keystore <Default_Datadir>/testnet/keystore
```


## Generate PDBFT priv_validator.json(Participation in consensus. If you have one,just skip this)
```
$ pchain gen_priv_validator YourRewardAddress --datadir <Default_Datadir>/testnet
```

After run the command ,you will get a file 'priv_validator.json' in the <Default_Datadir>/testnet directory (the default data directory is ~/.pchain on Linux)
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

More details about 'priv_validator.json',please read [PDBFT-Consensus-JSON](https://github.com/pchain-org/pchain/wiki/PDBFT-Consensus-JSON)

## Launch Pchain Testnet With Option '--mine'

Before you run the command below,you must finish the steps above
 1. [Generate A New Account For PDBFT Reward](https://github.com/pchain-org/pchain/wiki/How-To-Become-A-Validator#generate-a-new-account-for-pdbft-reward)
 2. [Generate PDBFT priv_validator.json](https://github.com/pchain-org/pchain/wiki/How-To-Become-A-Validator#generate-pdbft-priv_validatorjsonparticipation-in-consensus-if-you-have-onejust-skip-this)

```
$ pchain --testnet --networkid=10000 --port=30201 --mine
```

You can set your datadir by add options '--datadir', now you need to change Default_Datadir to your datadir

## Choose A Way To Interact With Pchain(RPC Or IPC)
you can read [How To Interact With Pchain](https://github.com/pchain-org/pchain/wiki/How-To-Interact-With-Pchain)

Recommend To Use IPC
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


## Get Current Epoch Details
Get the Epoch Details By RPC [tdm_getEpoch(currentEpochNumber)](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getepoch)

Get the Epoch Details By IPC [tdm.getEpoch(currentEpochNumber)](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmgetepoch)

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

## Vote For Next Epoch(vote_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= vote_end_block)
Vote By RPC [tdm_votenextepoch](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_votenextepoch)

Vote By IPC [tdm.voteNextepoch](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmvotenextepoch)

Tips:If your accounts are locked,you need to [Unlock Your Account](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

```javascript
IPC Console
>var from = "0xFD6AA07FF92907886B10B8E8863DDF8BA1902109";
>var voteHash = "0xa394508546db4256283598119da9638fdb62655572722c6e2abea5f150512f2d";
>tdm.voteNextEpoch(from,voteHash);
>0xab258f6c0d3cbcf1e8b2735033045147e23db1577917cc6f0c95ee9747aaffcf
```

You can check transaction status By [getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)


## Reveal Vote For Next Epoch(reveal_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= reveal_end_block)
Reveal Vote By RPC [tdm_revealvote](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_revealvote)

Reveal Vote By IPC [tdm.revealVote](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmrevealvote)

Tips:If your accounts are locked,you need to [Unlock Your Account](https://github.com/pchain-org/pchain/wiki/Managing-Your-Accounts#unlock-your-account)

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

You can check transaction status By [getTransactionReceipt](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethgettransactionreceipt)

## Get the next Epoch Validators(reveal_end_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= end_block)

You can get the validators of the next epoch.

Get By RPC [tdm_getnextepochvalidators](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getnextepochvalidators)

Get By IPC [tdm.getNextEpochValidators](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmgetcurrentepochnumber)

```javascript
IPC Console
>tdm.getNextEpochValidators();
```


