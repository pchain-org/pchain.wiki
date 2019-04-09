First, sync child_0's block
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/child_0_config.tar.gz -P ~
cd ~
tar -zxf child_0_config.tar.gz
cp ~/child_0_config/run.sh ~/pchain/
mkdir ~/pchain/.pchain/child_0
cp ~/child_0_config/*.json ~/pchain/.pchain/child_0/
cd ~/pchain
sudo killall -9 pchain
sudo chmod -R 777 ~/pchain
./bin/pchain --datadir=~/pchain/.pchain init ~/pchain/.pchain/child_0/eth_genesis.json child_0
./run.sh
```
Wait a few seconds and enter child_0's console
```
./bin/pchain attach .pchain/child_0/pchain.ipc
```
And type `pi.getBlock(0).hash`, if it returns `"0x0bb3cd96500c814d39901c120ec2a78385781a58ce5bd6ed1a272b4ee5cb8435"`, you are running child_0 successful.