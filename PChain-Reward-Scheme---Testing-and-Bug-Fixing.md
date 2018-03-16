以下是截至2018年3月16日，对现有Reward Scheme的bug修复及测试结果

修复了以下内容
1. 将Reward Scheme中如下字段从int类型改为big.Int类型，并修改相关的运算方法及转换方法
        totalReward，preAllocated，rewardFirstYear，addedPerYear，descendPerYear，allocated
   将Epoch中的RewardPerBlock 字段从int类型改为big.Int类型，并修改相关的计算方法及转换方法

2. 修复Epoch.LoadOneEpoch 方法，调用Load Reward Scheme 避免Epoch.RS空指针异常

3. 修复Epoch里的StartTime EndTime的日期格式化问题，统一使用 time.RFC3339Nano

4. Epoch.ShouldProposeNextEpoch 方法增加NextEpoch判断，保证NextEpoch只会propose一次

5. Epoch.Copy 方法，增加一个控制参数copyPrevNext，用来防止递归调用后导致的死循环

6. 切换Epoch时，设置上一个Epoch的EndTime，以及新Epoch的StartTime，并增加返回新Epoch的指针，使得切换生效
   删除将当前Epoch设置为上一个的代码，避免Epoch.Copy时死循环

7. Commit Block 时，State.ApplyBlock 增加RewardPerBlock 参数，以便后续可以用来计算奖励

8. ABCI CommitSync接口，增加RewardPerBlock string参数，所有相关的Client，Server端，及protobuf接口增加相应参数

9. ValidatorsStrategy.AccumulateRewards 方法，每个账户的奖励计算公式修改为先用总奖金乘以个人份额再除以全部的份额，以减少除法带来的精度误差

以下为简单验证测试结果
将每年的Epoch数量设置为 525600 （60 * 24 * 365)，则大约每分钟会切换一个Epoch
区块的生成速度大约为1秒/个，将起始区块范围设置为0-60，假设每个区块的奖励额度为5，则第一年的总奖励额度为 157680000 (525600 * 60 * 5)
运行后测试结果如下

|Epoch	|区块范围    |	区块数量	  |  每个区块的奖励
|-------|-----------|-------------|----------------
|0	|0   - 60   |   60	  |	5
|1	|61  - 106  |	45	  |	6
|2	|107 - 165  |	58	  |	5
|3	|166 - 224  |	58	  |	5
|4	|225 - 283  |	58	  |	5
|5	|284 - 342  |	58	  |	5
|6	|343 - 401  |	58	  |	5
|7	|402 - 460  |	58	  |	5

最后的结果，区块数量稳定在58左右，奖励稳定在5，符合预期结果