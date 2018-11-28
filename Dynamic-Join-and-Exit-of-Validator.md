# The Dynamic Join-and-Exit Mechanism of the PCHAIN Validator
Currently, public blockchains primarily adopt PoW (Proof of Work) and PoS (Proof of Stake) consensus mechanisms. The consensus mechanism of PoW is achieved through successful mining by a miner, followed by other miners who similarly perform PoW computations for their blocks. PoS, on the other hand, usually adopts the BFT consensus series, achieving consensus by relying on more than a certain number (e.g. two-thirds) of Validators to vote consistently on a block.
A PoS public chain that requires consensus from Validators usually prevents attacks from malicious nodes by using a built-in Validator, in which the number of nodes is relatively small. For example, some public chains use 21 Validator nodes and others only use 5 to 7. This is contrary to the decentralized spirit of blockchain and it is easy to reach the critical one-third point where consensus cannot be achieved.

In order to solve the problems above, PCHAIN adopts its own unique PDBFT consensus mechanism which supports thousands of Validator nodes to efficiently reach consensus. It also enables a dynamic-join-and-exit mechanism for the Validator, eliminates manual intervention, and automatically replaces the Validator nodes, thus effectively maintaining the decentralization features of blockchain. The dynamic-join-and-exit mechanism of PCHAIN is described below.
In PCHAIN, the Validator is not allowed to make changes within an Epoch (about one month). When preparing to enter the next Epoch, the Validator can bid to be included. As the next Epoch is entered, the Validator will be rotated according to the bidding results, and the next Epoch will use the new ValidatorSet for reaching consensus. The dynamic join-and-exit process of Validators is divided into three stages: participation in the sealed-bid, revealing of the open bid, and rotation in order.

1. Participation in the sealed-bid
When an Epoch reaches 75% of the total time period (the number of Epoch Blocks), participation in the next round of Validator bidding can begin. Before bidding, users prepare the following parameters: {**address**, **public key**, **number of bets**, **Hash**}

**Address** – the account identifier on PCHAIN and the primary identifier of the Validator

**Public key** – used for verification of the Validator signature to ensure that messages are sent or approved by the Validator. The user should save the corresponding private key and use it when signing the information.

**Number of bets** – The number of PAI tokens that are staked as a Validator (PAI is the native token of PCHAIN).

**Hash** – SHA3 hash of the first three parameters.

The user keeps {**address**, **public key**, **number of bets**}, and uploads only the Hash to the PCHAIN chain through the RPC provided by PCHAIN for the Validator competition.

This stage ends when 85% of the total Epoch time period is reached. The Validators collected during this period will be the competitors of the next Epoch Validator. Only the **Hash** is sent out during this stage and the **address**, **public key**, and the **number of bets** are hidden so that other competitors will not know the bidding information and maliciously raise the bidding price.

1. Revealing of the open bid
When an Epoch reaches 85% of the total time period (the number of Epoch Blocks), the sealed-bid period ends and the next round of Validator bidding begins.

The bidding is carried out in the following manner. The user will upload the **address**, **public key**, and **number of bets** prepared for the previous round of bidding to the chain through the RPC provided by PCHAIN. After receiving these parameters, the PCHAIN chain will calculate the SHA3 hash of the three parameters and compare them with the **Hash** sent during the sealed-bid stage to determine whether they are equal. If they are equal, the Validator will be included in the competition scope. If not, the Validator will be excluded.

This round of bidding ends when 95% of the total time period is reached. At the end of this stage, all Validators who will participate in the competition for the next Epoch will be determined.

1. Rotation in order
After all the Validators participating in the competition are determined, the ValidatorSet for the next Epoch will be determined as follows:
* Set **MinValidator**, the minimum number of Validators, to ensure the stability of the system; set **MaxValidator**, the maximum number of Validators, to avoid exceeding the performance limit of the system.
* If all Validators in the previous Epoch did not participate in bidding, the parameters of the Validators are calculated according to their original {**address**, **public key**, **number of bets**}, and sorted together with the new bidding Validators according to the **number of bets**. 
* Take the Validators between MinValidator and MaxValidator as the ValidatorSet of the next Epoch according to the descending order of the number of bets.
Finally, consensus of the next Epoch can be reached based on the new ValidatorSet.
