 >Spark 中作业的执行均是基于最底层的数据RDD。RDD是Lazy级别，转化操作不会产生作业的调度，只有触发RDD的行动操作才会产生.

 >Spark的一个应用会产生很多作业提交Spark的一个应用会产生很多作业提交，作业之间的调度有两种调度模式，分别为FIFO(默认)和FAIR. 一个作业的提交由DAGScheduler完成，并且根据RDD之间依赖关系的划分需要调度的阶段，最终将作业阶段提交给TaskScheduler.

 >作业由FinalRDD的动作调用SparkContex的runjob，进而调用DAGScheduler.runJob产生，将作业提交的消息交给内部类DAGSchedulerEventProcessLoop，该类会定时处理接收到的消息
   `/** Timer that tracks the time to process messages in the DAGScheduler's event loop */
  val messageProcessingTimer: Timer =
    metricRegistry.timer(MetricRegistry.name("messageProcessingTime"))`

  >收到消息以后，DAGScheduler由FinalRDD开始生成ResultStage，并寻找依赖关系中的ShuffleDependency，调用getOrCreateShuffleMapStage得到相应的ShuffleMapStage，形成ResultStage的parent Stage.