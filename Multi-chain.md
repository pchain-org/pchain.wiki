
1, what is multi-chain

多链是pchain所支持的多个链条并存的结构，由一条主链和多个并行的子链构成。这也是多链名称的由来。

2, responsibilities of different types of chain

Pchain中有两种类型的链条，一种是主链，在pchain中只存在一条。另外一种是子链，可以有多条；子链在pchain中可以存在多条，相互之间独立并且对等。

主链主要负责账户资金的存储和中转，以及子链相应数据的存证。子链主要负责智能合约的执行。主链和子链都使用PAI(pchain的内生toke)进行交易费用的支付；子链的PAI和主链的PAI具有同样的价值，子链之间的PAI通过主链进行中转。

3, design for multi-chain  

  * every chain has its own stack(consensus, tx, block,evm)

  主链和子链都分别运行自己的协议栈(stack)，这些协议栈在大部分的模块上都采用相同的逻辑。例如共识系统(PDBFT)，交易的接收与处理，区块的存储，包括EVM的执行等等。

  不同之处主要在于，主链的stack限制了智能合约部署的交易，子链初始化时不发行token。

 * rpc

pchain针对多链结构对RPC模块进行了改造，每条链独立地处理各自接收到的rpc请求。在调用时，在url中增加链条的id来进行区分。例如访问子链childchain-0，采用post调用的url为http://pchain-node/childchain-0。

  * p2p

  得益于ethereum的p2p模块设计，在每个链条启动时，只需要在ProtocolManager中加入相应的对应关系，p2p消息在某条子链发送之后可以发送到其他节点相对应的链条。

  * chain manager and cross-chain helper

  处于链条之外的还有两个实体，一个是对链条信息进行管理的实体-ChainManager，该实体主要处理各个链条自身的信息（例如当前的epoch和对应的validator），以及链条的启动流程。

  另一个是CrossChainHelper，这个实体主要注入到各个链条的stack之中，当主/子链条在stack内部需要调用跨链的功能时提供相应的协助。

4, what multi-chain can supply

  * Easily create company’s own chain

  * multi-chain can co-operate together to achieve large scale business logic
