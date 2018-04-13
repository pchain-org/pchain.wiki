Pchain 客户端需求定义

1.	改造以太坊已有的nodejs库，例如web3.js 等；制定任务 2、3 的时间节点（ - 4.13）

2.	token添加查看以及函数操作(balance查看及转移)

2.1     本地运行成功(-4.17)

2.2     禁掉P2P部分代码(-4.20)

2.3     web3.js改造完成(-4.20)

2.4     token添加查看以及函数操作(-4.30)

3.	共识部分功能

3.1.	列出某一个Epoch的共识节点信息（epoch高度，激励，validator集合）

3.2	通知用户新的validator加入

3.3	接受validator的加入申请

3.4	现有validator申请退出

3.5	列出 block(tendermint/ethereum) 信息

3.6     列出激励方案和当前Epoch的奖励

4.	新建pchian的nodejs的npm包项目，对外提供pchain项目的nodejs包

5.	其他功能（有待细化）

5.1	钱包账户管理,钱包的创建,加密，删除,备份，导入。账户的新增，keystore解锁，签名

5.2	solidity代码的编辑,部署以及合约函数的调用



Note：构建pchain客户端，暂定windows版本，mac版本

