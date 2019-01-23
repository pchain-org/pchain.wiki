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
cd pchain/
find . -name '*.sh' | xargs chmod +x
chmod +x bin/pchain
./bin/pchain -datadir .pchain init .pchain/pchain/eth_genesis.json
chmod -R 777 .pchain/*
./bin/pchain -datadir .pchainDevAccount init_eth_genesis "{10000000000000000000000000000000000, 100}"
chmod -R 777 .pchainDevAccount/*
cp -r .pchainDevAccount/pchain/priv_validator.json .pchain/pchain
cp -r .pchainDevAccount/pchain/keystore .pchain/pchain/
./run_pchain.sh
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


### Note:
1. After installation, the test network has been successfully connected.

2. To facilitately participate in validator voting,
   command "pchain/.pchain/pchain/priv_validator.json" is used to create a default address.

   The default address has no balance, get free tPAI via https://testnet.pchain.org/vfaucet.html

3. When mainnet launched, there will be no default address. Please use your personal address to vote and send transactions.



