Pchain is a blockchain system based on the PDBFT consensus mechanism, which requires regular replacement of Validators to ensure system security.

EPOCH is the update cycle of the Validator, which is about 30 days.

To become a Pchain's validator, you can participate by voting. The voting is divided into two phases: Vote and Reveal Vote.

EPOCH Phase| Operation
----------|-----
75%~85% | Vote
85%~95% | Reveal Vote
95%~100% | Rotation in order and determine the Validators for next Epoch

## Choose A Way to Interact With Pchain(RPC Or IPC)
you can read [How To Interact With Pchain](https://github.com/pchain-org/pchain/wiki/How-To-Interact-With-Pchain)

## Get Current Epoch Details
Get the Epoch Details By RPC [tdm_getEpoch](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getepoch)

Get the Epoch Details By IPC [tdm.getEpoch(currentEpochNumber)](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getcurrentepochnumber)

you can get the Epoch Details
```javascript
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

## Generate PDBFT priv_validator.json(Participation in consensus. If you have one,just skip this)
```
pchain gen_priv_validator YourRewardAddress
```
You can set your own datadir by '--datadir yourOwnDir'

After run the command ,you will get a file 'priv_validator.json' in the datadir directory (the default data directory is ~/.pchain on Linux)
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

If you do not have a address for reward, you can run 'pchain account new' to get one.


## Vote For Next Epoch(vote_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= vote_end_block)
Vote By RPC [tdm_votenextepoch](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_votenextepoch)

Vote By IPC [tdm.votenextepoch](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmvotenextepoch)


## Reveal Vote For Next Epoch(reveal_start_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= reveal_end_block)
Reveal Vote By RPC [tdm_revealvote](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_revealvote)

Reveal Vote By IPC [tdm.revealvote](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmrevealvote)

## Get the next Epoch Validators(reveal_end_block  <= [currentBlockNumber](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3ethblocknumber) <= end_block)

You can get the validators of the next epoch.

Get By RPC [tdm_getnextepochvalidators](https://github.com/pchain-org/pchain/wiki/JSON-RPC#tdm_getnextepochvalidators)

Get By IPC [tdm.getnextepochvalidators](https://github.com/pchain-org/pweb3/wiki/JavaScript-API#web3tdmgetcurrentepochnumber)













