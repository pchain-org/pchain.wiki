
### For ubuntu 16.04:

1, install go lang above [v1.10](https://golang.org/dl/)

2, suppose work directory is ~/

    cd ~/

3, get source code from github to one directory
  
    mkdir source
    cd source
    git clone https://github.com/pchain-org/pchain.git

4，make another directory outside 'source' such as 'pchain', and come into that directory

    mkdir pchain
    cd pchain
  
   make a new directory and adjust the directories

    mkdir -p src/github.com/pchain
    cp ~/source/pchain/* src/github.com/pchain/ -rf
    mv src/github.com/pchain/\!\!restore\!\!/* .
  
  if the *.sh files are not executable, add executable attribute to them

    find . -name '*.sh' | xargs chmod +x
  
  build the pchain

    ./build.sh
  
  an executable file 'pchain' should be generated under ./bin/, run help

    ./bin/pchain help

  should show the result of help content like in [Command Line Options](https://github.com/pchain-org/pchain/wiki/Command-Line-Options)
  
6, follow the instructs to make it run in single node,

   6.1 make it simple to run pchain

	sudo cp ./bin/pchain /usr/local/bin/

  create 5(you can change it) accounts with specified balance, will generate eth_genesis.json

	pchain --datadir .pchain init_eth_genesis "{10000000000000000000000000000000000, 100}, {10000000000000000000000000000000000, 100}, { 10000000000000000000000000000000000, 100}, {10000000000000000000000000000000000, 100}, { 10000000000000000000000000000000000, 100}"

  generate the pchain genesis.json with epoch/reward scheme parameters

	pchain --datadir .pchain init .pchain/pchain/eth_genesis.json

  start pchain node, run run.sh(you may need adjust the content in it) with more log output

	./run.sh

   6.2 login to another console and run this command to check the log

	tail -f pchain.log

The instrunctions above shows how to build and run pchain in one node, to run pchain with multi-nodes/multi-chain under Ubuntu, you can refer to [Run pchain with scripts](https://github.com/pchain-org/pchain/wiki/Run-pchain-with-scripts)

### For Windows 10:

1, install go lang above [v1.10](https://golang.org/dl/); and install g++ by [mingw-w64](https://sourceforge.net/projects/mingw-w64/)

2, suppose work directory is c:\

    cd c:\

3, get source code from github to one directory
  
    git clone https://github.com/pchain-org/pchain.git
    
4, create directory under current directory
   
    cd c:\pchain\
    mkdir src\github.com\pchain\
   
   copy all directories/files except '!!restore!!', '.git', '!!readmefirst!!.txt' to the new created directory

5, copy all files under '!!restore!!' to current directory, then build the pchain

    ./build.bat
  
  an executable file 'pchain' should be generated under .\bin\, run help
  
    cd bin
    pchain.exe help

  should show the result of help content like in [Command Line Options](https://github.com/pchain-org/pchain/wiki/Command-Line-Options)
  
6, follow the instructs to make it run in single node,

   6.1 create 5(you can change it) accounts with specified balance, will generate eth_genesis.json

      cd c:\pchain\
      c:\pchain\bin\pchain.exe --datadir .pchain init_eth_genesis "{10000000000000000000000000000000000, 100}, {10000000000000000000000000000000000, 100}, { 10000000000000000000000000000000000, 100}, {10000000000000000000000000000000000, 100}, { 10000000000000000000000000000000000, 100}"

  generate the pchain genesis.json with epoch/reward scheme parameters

      c:\pchain\bin\pchain.exe --datadir .pchain init .pchain/pchain/eth_genesis.json

  start pchain node, run run.bat(you may need adjust the content in it) with more log output

      ./run.bat

   6.2 login to another console and run this command to check the log

      more pchain.log