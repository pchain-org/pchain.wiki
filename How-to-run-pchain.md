
How to run pchain
-------------------------
1. create dirs

    mkdir /home/ubuntu/pchain

    mkdir /home/ubuntu/pchain/bin

    mkdir /home/ubuntu/pchain/log

    mkdir /home/ubuntu/pchain/.pchain

    Download Script Files Path: [pchain_init_dirs](https://s3.us-east-2.amazonaws.com/download.pchain.org/pchain_init_dirs.zip)

    Build and start pchain: [Build-and-start-pchain](https://github.com/pchain-org/pchain/wiki/Build-and-start-pchain)

2. init the blockchain

in pchain dir, run following cmds

    ./bin/pchain --datadir .pchain init_eth_genesis "{10000000000000000000000000000000000, 100}"

this command will create eth_genesis.json, priv_validator.json and some other files in ".pchain" dir

and then init pchain with eth_genesis.json，

    ./bin/pchain -datadir .pchain init .pchain/pchain/eth_genesis.json



3.  Join Pchain main network

    Download Script Files Path: [pchain_init_dirs](https://s3.us-east-2.amazonaws.com/download.pchain.org/pchain_init_dirs.zip)

    Build and start pchain: [Build-and-start-pchain](https://github.com/pchain-org/pchain/wiki/Build-and-start-pchain)

    Use the above files to join the Pchain main network:

    Use the files in zip to replace 3 files as below in the local folder named pchain

    1).pchain/static-nodes.json

    2).pchain/pchain/genesis.json

    3).pchain/pchain/eth_genesis.json



4. start pchain

create /home/ubuntu/pchain/run_pchain.sh with following lines:

    #!/bin/bash

/home/ubuntu/pchain/bin/pchain --datadir=/home/ubuntu/pchain/.pchain --networkid=10000 --port=30201 --rpc --rpcport=6969 --rpcaddr=0.0.0.0 --rpccorsdomain=* --rpcapi=db,eth,net,web3,admin,tdm,miner,personal,chain,txpool --targetgaslimit=97123880000 --mine --syncmode "full" --gcmode=archive --verbosity=4 > /home/ubuntu/pchain/log/pchain.log 2>&1 &

and then run this file 

   ./run_pchain.sh
   
   login to another console and run this command to check the log

	tail -f log/pchain.log

5. check

wait a few minutes and send rpc to pchain node with command

	
	curl -X POST -H "Content-Type:application/json" --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":83}' localhost:6969/pchain


you can also do this with other tools like postman

if it returns the block number which is greater than 0
	
	{"jsonrpc":"2.0","id":83,"result":"0x378dd"}

then it means new blocks are being generated!

you can also attach to console with command 

    ./bin/pchain attach .pchain/pchain/geth.ipc

for more detail please check on following website:

https://github.com/pchain-org/pchain/wiki/JSON-RPC

https://github.com/pchain-org/pchain-cli/wiki/JSON-RPC
	