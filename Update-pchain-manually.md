### step 0
First, make sure your node is on pchain's mainnet
```
cd ~/pchain
sudo ./bin/pchain attach .pchain/pchain/pchain.ipc
```
After enter pchain's console, check block 0's hash
```
pi.getBlock(0).hash
```
If it returns
```
"0xc6ade9b78ac5f902cbb2809afbad4b0cf0ae5aeefca13fc2c49b01240bf2f8c3"
```
your node is on pchain's mainnet, please jump to step 1 to check other information. If not, follow the command bellow:
```
sudo /etc/init.d/pchainser stop
sudo killall -9 pchain
cd ~/pchain
sudo rm -r .pchain/chaininfo.db/ .pchain/nodes/ .pchain/tx3cache/ .pchain/pchain/data/ .pchain/pchain/geth/ .pchain/pchain/pchain.ipc
``` 

### step 1
please check pchain's version
```
cd ~/pchain
cat version
```
If the result is `1.0.13`, you have already installed the latest verison, just run `./run.sh`. If not, please jump to step 2.  

Now please make sure your crontab had been set correctly.
```
crontab -l
```
If it returns 
```
*/10 * * * * ~/pchain/scripts/updatefile.sh > ~/pchain/scripts/update.log
*/2 * * * * ~/pchain/scripts/monitor.sh > ~/pchain/scripts/monitor.log
```
you are running pchain service correctly, if not, please run `sudo /etc/init.d/pchainser restart`, and then check crontab again. If still not same with the result above, jump to step 3.

### step 2
If your version is lower than `1.0.13` or it returns ` No such file or directory`, please follow the steps bellow:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.13.tar.gz -P ~
cd ~
md5sum pchain_mainnet_v1.0.13.tar.gz
```
The output will look like this:
```
a38e9ed15100d2f37b6756ccc04c1898 pchain_mainnet_v1.0.13.tar.gz
```
Please make sure the hash is same with this.
```
tar -zxf pchain_mainnet_v1.0.13.tar.gz 
cp ~/pchain_mainnet_v1.0.13/scripts/updatefile.sh ~/pchain/scripts/
cp ~/pchain_mainnet_v1.0.13/scripts/monitor.sh ~/pchain/scripts/
cd ~/pchain
./scripts/updatefile.sh
```
When the scripts finished, please check your pchain version again
```
cd ~/pchain
cat version
```
If the output is `1.0.13`, you have finished this update.
Now please make sure your crontab had been set correctly.
```
crontab -l
```
If it returns 
```
*/10 * * * * ~/pchain/scripts/updatefile.sh > ~/pchain/scripts/update.log
*/2 * * * * ~/pchain/scripts/monitor.sh > ~/pchain/scripts/monitor.log
```
you are running pchain service correctly, if not, please run `sudo /etc/init.d/pchainser restart`, and then check crontab again.If still not same with the result above, jump to step 3.

### step 3
Please set the crontab manually
```
sudo /etc/init.d/pchainser stop
sudo crontab -u YourUserName ~/pchain/scripts/pchain.cron
crontab -l
```
it should return
```
*/10 * * * * ~/pchain/scripts/updatefile.sh > ~/pchain/scripts/update.log
*/2 * * * * ~/pchain/scripts/monitor.sh > ~/pchain/scripts/monitor.log
```
If the result is still not same with the result above, please contact us.


