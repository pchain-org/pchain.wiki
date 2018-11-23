1.  PCHAIN RPC API :  http://api.pchain.live:6969/child_0

2.  PCHAIN Smart Contract Language: Solidity Language 
    2.1	Now PCHAIN testnet 1.0 only support solidity version 0.3.0
        https://solidity.readthedocs.io/en/v0.3.0/

3.  PCHAIN inherits the RPC of Ethereum
    https://github.com/ethereum/wiki/wiki/JSON-RPC

4.  PCHAIN  Javascript API
    https://github.com/ethereum/web3.js
      
5.  Solidity IDE : remix (Recommend Firefox Browser)
    http://remix.ethereum.org/#optimize=false&version=soljson-v0.4.25+commit.59dbf8f1.js

6.  Smart Contract 
      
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


6.2 Deploy contract with web3(Javascript Demo)

    var helloworldContract = web3.eth.contract( ContractABI);
    var helloworld = helloworldContract.new(
                     {
                       from: YourAddress, 
                       data: ContractBytecode,
                       gas: '4700000'
                     }, function (e, contract){
                              console.log(e, contract);
                              if (typeof contract.address !== 'undefined') {
                                  console.log('Contract mined! address: ' + contract.address + ' transactionHash:        ' + contract.transactionHash);
                                 }
                      })






6.3   Interact with contract (Javascript Demo)

        var YourContract = web3.eth.contract(ContractABI);
        var  contractInstance = YourContract.at(ContractAddress);
        contractInstance.defaultCallObject = {};
        contractInstance.defaultTransactionObject = {gas: 4100000, value: 0,from:yourAddress};


        //set keyword
        contractInstance.set.sendTransaction(666, contractInstance.defaultTransactionObject, function(err, hash){
        	if(!err){
        		console.log(err);
        	}else{
        		console.log(hash);
        	}
            
        });


        //get keyword

         contractInstance.getKeyword.call(contractInstance.defaultCallObject, function(err, result){
            if(!err){
        		console.log(err);
        	}else{
        		console.log(result);
        	}
         });




