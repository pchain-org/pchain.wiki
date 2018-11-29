
1, what is multi-chain

Multi-chain is the structure of co-existing chains in pchain, it contains one main chain and necessary number of parallel child chains.

2, responsibilities of different types of chain

Pchain has two types of chains, one is main chain, there is only one main chain in pchain; another is child-chain, there could be many, and they are identical and independent.

Main chain is responsible for balance record/transfer, and storage of child-chains’ data. Child is responsible for smart contract’s running. For both main chain and child chains, PAI(pchain’s token) is paid for their transaction. PAI in mains and child chains have the same value, and can be transferred between main chain and child chains.

3, design for multi-chain  

  * every chain has its own stack(consensus, tx, block,evm)

     In pchain, main chain and child chains run their stacks individually, these stacks share same logic for most modules, such as consensus algorithm(PDBFT), receive and process of transaction, storage of block, execution of EVM etc.

     The difference between main’s stack and child chain’s stack is: the stack of main chain limits depolyment of smart contract; the stack of child chains does not issue their own token, main chain and child chains share one PAI.

  * rpc

      Pchain writes specific RPC logic for multi-chain, every child handles its own RPC requirements individually. When calling, it just needs adding chain id in url’s path to differentiate the chain which is the requirement for. For example, when access child chain ‘childchain-0’, the url to POST is http://pchain-node/childchain-0.

  * p2p

      By taking advantage of design of ethereum’s P2P module, when initials and starts one chain,  adding the mapping of chain and one sub protocol(just supplies a name) into ProtocolManager will make p2p messages are correctly routed within related chains.

  * chain manager and cross-chain helper

     There are 2 entities outside the stacks coordinating the chains. One is ChainManager, which holds all chain’s information such as epochs and their validators, and also manages the initialing/start process of all chain.

     Another is CrossChainHelper, which is injected into every chain’s stack. When main/child chain needs to retrieve cross-chain information or call cross-chain functions, CrossChainHelper will come in handy.

4, what multi-chain can supply

  * Easily create company’s own chain

     Any company has enough PAI and enough valitadors, it can create one child-chain in pchain. And this child chain would act as a normal public chain or consortium chain, the company will get all features blockchain technology supplies.

  * multi-chain can co-operate together to achieve large scale business logic

  由于每条链有独立的处理能力，所以当把业务模块进行拆分，各个业务模块之间可以独立执行的时候，可以将每个模块部署成一个链条，这样就算非常大型的业务也可以部署到pchain上。
