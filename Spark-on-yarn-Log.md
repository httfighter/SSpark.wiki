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
    spark.yarn.historyServer.allowTracking=true    （待验证）
 点击Yarn控制台上，应用点进去，应用结束之前tracking url为ApplicationMaster，可跳转到Spark Web UI, 应用执行结束后为History，跳转到配置的HistoryServer界面。

3、若关闭日志聚合，container日志存放在本地 YARN_APP_LOGS_DIR (yarn.nodemanager.log-dirs)，对应到container所在主机查看本地目录。该目录内容，默认会在应用运行结束后删除，配置yarn.nodemanager.delete.debug-delay-sec，延迟删除时间，里面存放container加载的环境变量或jar文件（待验证）

