## Create install.sh
```
touch install.sh
```

## The content of install.sh is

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
```
## Run install.sh
```
chmod +x install.sh

./install.sh
```

In case there is format issue, set format to unix with vi
```
:set ff=unix
```