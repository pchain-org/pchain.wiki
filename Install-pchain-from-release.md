Install latest pchain from release, the latest version can be find from [here](https://github.com/pchain-org/pchain/releases).  
Remember open port 30308 tcp&udp on your instance.

### Install pchain
Suppose the latest version is v1.0.19, you should run:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.19/pchain_mainnet_v1.0.19.tar.gz -P ~
tar -zxf pchain_mainnet_v1.0.19.tar.gz 
cd ~
mkdir -p pchain/log pchain/bin pchain/.pchain pchain/scripts
cp ~/pchain_mainnet_v1.0.19/pchain ~/pchain/bin/
cp ~/pchain_mainnet_v1.0.19/run.sh ~/pchain/
cd pchain
./run.sh
```
After this, you can [interact with pchain](https://github.com/pchain-org/pchain/wiki/How-To-Interact-With-Pchain). You can alse edit run.sh to run pchain with different command and flag. 

The hash of block 0 on mainnet is "0xc6ade9b78ac5f902cbb2809afbad4b0cf0ae5aeefca13fc2c49b01240bf2f8c3".

If you wanna run pchain's child chain, please follow this [guide](https://github.com/pchain-org/pchain/wiki/How-to-sync%20and%20run-child_0).

### Start auto-update service
We recommend you to start pchain auto-update service, so you don't need to update pchain manually after we release a new version.
```
sudo apt-get install jq
cd ~
cp ~/pchain_mainnet_v1.0.19/pchain.cron ~/pchain/scripts/
cp ~/pchain_mainnet_v1.0.19/scripts/* ~/pchain/scripts/
sudo crontab -u YourUserName ~/pchain/scripts/pchain.cron 
crontab -l
```
If it returns 
```
*/10 * * * * ~/pchain/scripts/updatefile.sh > ~/pchain/scripts/update.log
*/2 * * * * ~/pchain/scripts/monitor.sh > ~/pchain/scripts/monitor.log
```
You have started the service correctly.

### check
Attach to the console 
```
cd ~/pchain
./bin/pchain attach .pchain/pchain/pchain.ipc
>pi.blockNumber
```
If the returned number changes continiously, you are running pchain successfully. 

You can check our latest height from our [Monitor](monitor.pchain.org) and [PIscan](https://piscan.pchain.org/). 
For more information, please go to [readme](https://github.com/pchain-org/pchain).
