Create install.sh
```
sudo touch install.sh

sudo ./install.sh
```
Install Script：

```
#!/bin/bash

cd 

wget https://s3.us-east-2.amazonaws.com/download.pchain.org/pchain_init_dirs.zip

apt-get install zip

unzip pchain_init_dirs.zip

mv pchain_init_dirs/pchain .

rmdir pchain_init_dirs/

cd pchain/

chmod +x bin/pchain

./bin/pchain -datadir .pchain init .pchain/pchain/eth_genesis.json

chmod +x run_pchain.sh

nohup ./run_pchain.sh

tail -f log/pchain.log
```