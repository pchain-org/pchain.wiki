### step 1
First, please check pchain's version
```
cd ~/pchain
cat version
```
If the result is `1.0.10`, you have already installed the latest verison. If not, please jump to step 2.  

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
If your version is lower than `1.0.10` or it returns ` No such file or directory`, please follow the steps bellow:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.10.tar.gz -P ~
cd ~
md5sum pchain_mainnet_v1.0.10.tar.gz
```
The output will look like this:
```
2150fdb3b4008ccde9a0cadf85831919 pchain_mainnet_v1.0.10.tar.gz
```
Please make sure the hash is same with this.
```
tar -zxf pchain_mainnet_v1.0.10.tar.gz 
cp ~/pchain_mainnet_v1.0.10/scripts/updatefile.sh ~/pchain/scripts/
cp ~/pchain_mainnet_v1.0.10/scripts/monitor.sh ~/pchain/scripts/
cd ~/pchain
./scripts/updatefile.sh
```
When the scripts finished, please check your pchain version again
```
cd ~/pchain
cat version
```
If the output is `1.0.10`, you have finished this update.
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


