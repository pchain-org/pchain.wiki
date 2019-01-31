Pchain is a blockchain system based on the PDBFT consensus mechanism. 

When you want to become a validator in pchain,you need to generate a PDBFT priv_validator.json .

```shell
$ pchain gen_priv_validator YourRewardAddress
```
If you already have one,just skip this.

After run the command ,you will get a file 'priv_validator.json' in the datadir directory (You can set your own datadir by '--datadir yourOwnDirectory')

| Platform | Default Datadir Directory |
|:-------|:--------|
| Linux | ~/.pchain |
| Mac | ~/Library/Pchain|
| Windows | %APPDATA%\Pchain|


## priv_validator.json Demo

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
. pubkey : consensus_pub_key

. privateKey : consensus_priv_key

