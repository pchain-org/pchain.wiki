1. Find out the existing P2P network solution for both Ethereum and Tendermint.
   Theory, Algorithm and which Protocol be used

Result：Ethereum P2P module is not used in Ethermint. We use go-p2p module in Tendermint only. But that module has been changed a lot since July 2017, and merge into the Tendermint project. So step 1 will be merge the p2p module to latest from official tendermint, then do some testing on that and modify if necessary.


2. Improve the P2P network performance by grouping the node with some kind of algorithm, to reduce the network traffic across the entire newtork.