First, please check pchain's version
```
cd ~/pchain
cat version
```
If the result is `1.0.03`, you have already installed the latest verison.
If the result is lower than `1.0.03`, please follow the steps bellow:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.03.tar.gz -P ~
cd ~
md5sum pchain_mainnet_v1.0.03.tar.gz
```
The output will look like this:
```
0801b96ffc4f37148a63700d03395bec pchain_mainnet_v1.0.02.tar.gz
```
Please make sure the hash is same with this.
```
tar -zxf pchain_mainnet_v1.0.03.tar.gz 
cp ~/pchain_mainnet_v1.0.03/scripts/updatefile.sh ~/pchain/scripts/
cp ~/pchain_mainnet_v1.0.03/scripts/monitor.sh ~/pchain/scripts/
```
Please make sure you have started pchain service.
```
cat /var/run/monitor.sh.pid
```
If it returns the pid, you are running pchain service, if not, please run `sudo /etc/init.d/pchainser start`
Wait about 20 mins to check pchain's version again
```
cd ~/pchain
cat version
```
If the output is `1.0.02`, you have finished this update.
