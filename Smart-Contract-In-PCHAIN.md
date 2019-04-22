Smart Contract In PCHAIN

1.PCHAIN RPC API : http://api.pchain.live:6969/child_0

2.PCHAIN Smart Contract Language: Solidity Language

2.1Now PCHAIN testnet 1.0 only support solidity version 0.3.0

https://solidity.readthedocs.io/en/latest/

3.PCHAIN inherits the RPC of Ethereum

https://github.com/ethereum/wiki/wiki/JSON-RPC

4.PCHAIN Javascript API

https://github.com/ethereum/web3.js

5.Solidity IDE : remix (Recommend Firefox Browser) http://remix.ethereum.org/#optimize=false&version=soljson-v0.4.25+commit.59dbf8f1.js

6 .Smart Contract

6.1 helloworld.sol

    
pragma solidity ^0.4.23;

contract Helloworld{
    uint256 public keyword;

    function set(uint256 k) public{
        keyword = k;
    }

    function getKeyword() public constant returns(uint256 k){
        k = keyword;
    }
}
    




