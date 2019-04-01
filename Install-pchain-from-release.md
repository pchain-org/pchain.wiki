Install latest pchain from release and run:
```
wget https://github.com/pchain-org/pchain/releases/download/v1.0.01/pchain_mainnet_v1.0.13.tar.gz -P ~
tar -zxf pchain_mainnet_v1.0.13.tar.gz 
cd ~
mkdir -p pchain/log pchain/bin pchain/.pchain
cp ~/pchain_mainnet_v1.0.13/pchain ~/pchain/bin/
cp ~/pchain_mainnet_v1.0.13/run.sh ~/pchain/
cd pchain
./run.sh
```

