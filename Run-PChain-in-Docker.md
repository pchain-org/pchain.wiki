## Run PChain on Dockers
One of the quickest ways to get PChain up and running on your machine is by using Docker.

### Get docker on your PC
First make sure you have docker installed on your PC.   

#### Get docker on Ubuntu
If your PC's operating system is Ubuntu, you can get docker as follows:   

```
$ sudo apt-get remove docker docker-engine docker-ce docker.io
$ sudo apt-get install  docker
$ sudo apt-get install -y docker.io
$ sudo apt-get install  docker-registry
$ sudo systemctl start docker
$ sudo systemctl enable docker
```
To see more details, you can see the [Docker Official install Guide (Ubuntu)](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

_Note:_   
_To install Docker CE, you need the 64-bit version of one of these Ubuntu versions:_   
* _Bionic 18.04 (LTS)_
* _Xenial 16.04 (LTS)_
* _Trusty 14.04 (LTS)_

#### Get docker on Windows and Mac OS
You can find Install Package on [Docker Official website](https://www.docker.com/get-started).   
If you want to run docker on windows, **_DO NOT_** use windows containers but use Linux containers. And make sure the _Virtualization Technology_ is enabled.   
To see more details, you can see the [Docker Official install Guide (Windows)](https://docs.docker.com/docker-for-windows/install/) and 
[Docker Official install Guide (Mac OS)](https://docs.docker.com/docker-for-mac/install/).

*Running docker requires a 64-bit operating system, win7 or higher, and supports " Hardware Virtualization Technology", and "virtualization" is available.*   

### Build Pchain Dockerfile
To Run Pchain on dockers, you might make Pchain docker image from `Dockerfile` as follows:    
You might execute the commands follows in pchain folder.

```
$ cd pchain
$ docker build -t pchian . 
```

You can see the images status by:

```
& docker images
```

If the pchain images has been built correctly, you can find a images called `pchain` and the `TAg` is `latest`.

### Start the containers
When the pchain's docker image has been built, you can start pchian in docker:

```
& docker run -it pchain
```

And you can see the containers status:   

```
$ docker ps -a
```

### Single-node on docker

To run single-node pchain on docker, you might execute `docker run -it pchain`. And create accounts with specified balance, will generate eth_genesis.json:

```
$ ./pchain --datadir pchainData init_eth_genesis "{10000000000000000000000000000000000, 100}"
```

Generate the pchain genesis.json with epoch/reward scheme parameters:

```
./pchain --datadir pchainData init pchainData/pchain/eth_genesis.json
```

start ehtermint node, `run_debug.sh` with more log output

```
$ ./run.sh
```
_Note: You can see more details in [README](https://github.com/pchain-org/pchain/blob/master/README.md)_.

### Multi-node on docker
As a developer, As a developer, you can deploy multiple nodes through docker. 
Test jobs can be made more convenient with docker multi-nodes.

#### Add a ordinary node 

Start another docker contain, build a fresh node('B') but don't start it (not run the `./run.sh`).   
Here are the steps to make the new node ('B') join existing node ('A'):
* stop pchain on A
* add the peer entry,
    * add B's ip:port(say 172.17.0.3:46656) to A's `config.toml`,
    * add A's ip:port(say 172.17.0.2:46656) to B's `config.toml`.
Then, A's config.toml should look like:

```
#This is a TOML config file.
moniker = "anonymous"
node_laddr = "tcp://0.0.0.0:46656"
seeds = "172.17.0.3:46656"
fast_sync = true
db_backend = "leveldb"
log_level = "notice"
```

_Note: For more information, see [toml official guide](https://github.com/toml-lang/toml)._

* Copy A's `genesis.json` and `eth_genesis.json` to B, make their genesis.json keep the same, therefor the validators are the same between A and B.
* Add A's `enode` to B, you can get A's  `enode` by RPC command as follows:

```
curl -H "Content-Type:application/json" -X POST -d '{"method": "admin_nodeInfo", "params": [],"id":1}' "http://x.x.x.x/pchain"
```

* Run pchain on A and B (order is not relevant). After connected, B should start synchronize blocks from A, and they will have the same blockchain behaviors when synchronzation is done.

#### Add a validator node

Here is the step to make a node to be a validator, joining to existing validator(s).   
We assume there already are/is existing validators, with default single-node deployment, the node itself will be a validator.

* Start a new container from pchain image, add a new node ('C') to the existing network but don't start it (not run the `./run.sh`).
* Pick one validator (node 'A'), add C's pub-key (the long hex-string of `pub_key` part in `/path/to/priv_validator.json`) 
to A's `validators` part in A's `/path/to/genesis.json`. then A's `validators"` part in `genesis.json` should look like:
```
"validators": [
                ...
                {
                		"eth_account": "0x7eff122b94897ea5b0e2a9abf47b86337fafebdc"
                        "amount": 10,
                        "name": "",
                        "pub_key": [
                                1,
                                "AE7AF8281D31B9A2CB0A9BC75D925CAD7E8DD6781601EF1519E0B0E01612F1FA"
                        ]
                },
                { #here is C's pub-key part
                        "eth_account": "0x32ef122b94897ea5b0e2a9abf4cda6337fafebdc"
                        "amount": 10,	#vote power
                        "name": "",   #name, could be empty
                        "pub_key": [  #pub-key part
                                1,
                                "E94937710077B38C2A1334B89B394D61CFBFEE732A54F9358A73E36ED0827B9A" #copy from C's priv_validator.json
                        ]
                },
                ...
        ]
```

_Note: Make sure C's amount is smaller than 1/2 of the sum of all other validators' amount. (**It is important, this follows the consensus algorithm of tendermint !!!**)_

* Copy A's `genesis.json` and `eth_genesis.json` to all other nodes within the network, including C.
* Stop all nodes within the network.
* Start all nodes with C the last one to start.
* Extension: This should work for batch-add of new validators.

#### Multi-node automated deployment
`openssh-server` `net-tools` `curl` are installed in images. And all operation command are contain in `add_node.sh`. 
You might execute this command step by step but not in one time.