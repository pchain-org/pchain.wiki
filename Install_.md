## Create
```
touch install.sh

chmod +x install.sh

./install.sh
```
## Copy install Script

```
#!/bin/bash
cd
wget https://github.com/pchain-org/pchain/releases/download/pre-release/pchain_init_dirs.zip
apt-get install zip
unzip pchain_init_dirs.zip
mv pchain_init_dirs/pchain .
rmdir pchain_init_dirs/
cd pchain/
chmod +x bin/pchain
./bin/pchain -datadir .pchain init .pchain/pchain/eth_genesis.json
chmod +x run_pchain.sh
./bin/pchain -datadir .pchainDevAccount init_eth_genesis "{10000000000000000000000000000000000, 100}"
cp -r .pchainDevAccount/pchain/priv_validator.json .pchain/pchain
cp -r .pchainDevAccount/pchain/keystore/UTC--* .pchain/pchain/keystore/
nohup ./run_pchain.sh
tail -f log/pchain.log
```

# Open the script file with vi and enter it in command mode# 

set ff=unix