Install latest pchain from release and run:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.15.tar.gz -P ~
tar -zxf pchain_mainnet_v1.0.15.tar.gz 
cd ~
mkdir -p pchain/log pchain/bin pchain/.pchain
cp ~/pchain_mainnet_v1.0.15/pchain ~/pchain/bin/
cp ~/pchain_mainnet_v1.0.15/run.sh ~/pchain/
cd pchain
./run.sh
```

