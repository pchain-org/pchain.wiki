Create install.sh
```
sudo touch install.sh

sudo ./install.sh
```
Install Script：

```
#!/bin/bash
cd
sudo wget https://github.com/pchain-org/pchain/releases/download/pre-release/pchain_init_dirs.zip
sudo apt-get install zip
sudo unzip pchain_init_dirs.zip
sudo mv pchain_init_dirs/pchain .
sudo rmdir pchain_init_dirs/
cd pchain/
sudo chmod +x bin/pchain
sudo ./bin/pchain -datadir .pchain init .pchain/pchain/eth_genesis.json
sudo chmod +x run_pchain.sh
sudo nohup ./run_pchain.sh
sudo tail -f log/pchain.log
```