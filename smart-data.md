1）现有实现：

1，源数据放在本地数据库(level db)

数据结构采用merkle tree存储，(Entity, Attribute, Value)

2，SDAttribute(entity)， ->(offset, length)      返回一个Entity的Attribute列表

   SDValue(entity, attribute) ({offset, length}, {offset, length}) 返回一个Entity Attribute的值


***
   
2）展示方案

概要：

    智能数据放在数据库中，执行新增的 智能数据指令 读取并显示

详细步骤：

    第一步：展示数据库中没有源数据，然受输入汇编代码（包含智能数据新指令）并执行，返回失败（数据为空）

    第二步：导入相关源数据到数据库，（说明在真实情况下，源数据会来自于网络的Oracle服务商）

    第三步：重新输入汇编指令（包含智能数据新指令）并执行，成功返回数据

以上步骤将会在屏幕上以命令行和数据结果进行展示


***


3）后续工作的考虑：

1，smart data源数据不能上链

2，如何保证复现从oracle取数据的证据；考虑保存数据+orcale签名到链上，以及通过gas限制大小

3，优Proposer执行一次smart data指令，然后将结果附加到proposed的block中，其他节点不需要重新请求oracle
