1. 日志级别设置

   启动时, 可以通过--verbosity参数设置log等级, 不设置, 默认info级别

   1 -- fatal;  2 -- error; 3 -- warn; 4 -- info; 5 -- debug 

   比如 --verbosity= 2 ,  设置为error级别
2. 日志使用

   模块在使用日志功能时, 需要先获取logger对象，比如 var logger = plogger.GetLogger("cmd")， 参数是模块名称

   而后调用对于的log方法，比如：logger.Info("setVerbosity level ", verbosity)

   需要说明的是，如果有格式化参数， 需要使用 Infof 函数， 比如 logger.Infof("converted %d canonical numbers...", cnt)
3. 其他

   日志保存在 /tmp/ 目录下， 名称pchain.日期-小时.log, 比如： pchain.20180408-08.log 