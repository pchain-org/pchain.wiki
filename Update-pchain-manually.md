First, please check pchain's version
```
cd ~/pchain
cat version
```
If the result is `1.0.04`, you have already installed the latest verison.
If the result is lower than `1.0.04` or it returns ` No such file or directory`, please follow the steps bellow:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.04.tar.gz -P ~
cd ~
md5sum pchain_mainnet_v1.0.04.tar.gz
```
The output will look like this:
```
8408ae1a56a763b6b284e3df319dc377 pchain_mainnet_v1.0.04.tar.gz
```
Please make sure the hash is same with this.
```
tar -zxf pchain_mainnet_v1.0.04.tar.gz 
cp ~/pchain_mainnet_v1.0.04/scripts/updatefile.sh ~/pchain/scripts/
cp ~/pchain_mainnet_v1.0.04/scripts/monitor.sh ~/pchain/scripts/
cd ~/pchain
./scripts/updatefile.sh
```
When the scripts finished, please check your pchain version again
```
cd ~/pchain
cat version
```
If the output is `1.0.04`, you have finished this update.
Please make sure you have started pchain service.
```
cat /var/run/monitor.sh.pid
```
If it returns the pid, you are running pchain service, if not, please run `sudo /etc/init.d/pchainser start`

