程序运行结束后查看日志

    1、日志聚合开关，命令查看
    开关：yarn.log-aggregation-enable
    后台命令：yarn logs -applicationId <app ID>
    日志存放目录： {yarn.nodemanager.remote-app-log-dir}/${user}/{yarn.nodemanager.remote-app-log-dir-suffix}

    2、需要额外安装Spark HistoryServer和Yarn的jobHistory
  
   yarn.log.server.url = http://host:port/jobhistory/logs     
   spark.yarn.historyServer.address=host:port                 
   spark.eventLog.enabled=true
   spark.eventLog.dir                  // 本地或hdfs,本地路径有局限，最好配置hdfs目录
   spark.history.fs.logDirectory       // 与上面的目录相同
   spark.yarn.historyServer.allowTracking=true   

