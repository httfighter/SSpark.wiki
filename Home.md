 >Spark 中作业的执行均是基于最底层的数据RDD。RDD是Lazy级别，转化操作不会产生作业的调度，只有触发RDD的行动操作才会产生.

 >Spark的一个应用会产生很多作业提交Spark的一个应用会产生很多作业提交，作业之间的调度有两种调度模式，分别为FIFO(默认)和FAIR. 一个作业的提交由DAGScheduler完成，并且根据RDD之间依赖关系的划分需要调度的阶段，最终将作业阶段提交给TaskScheduler.

 >作业由FinalRDD的动作调用SparkContex的runjob，DAGScheduler.runJob，进行作业提交，这里会发生阻塞，直到返回作业成功或者失败的结果

    val waiter = submitJob(rdd, func, partitions, callSite, resultHandler, properties)
    ThreadUtils.awaitReady(waiter.completionFuture, Duration.Inf)

>提交作业产生JobWaiter对象，利用Future和Promise实现作业堵塞，直到所有的任务都执行完毕

    override def taskSucceeded(index: Int, result: Any): Unit = {
    // resultHandler call must be synchronized in case resultHandler itself is not thread safe.
    synchronized {
      resultHandler(index, result.asInstanceOf[T])
    }
    if (finishedTasks.incrementAndGet() == totalTasks) {
      jobPromise.success(())
     }
    }


>submitJob, 将作业提交的消息交给内部类DAGSchedulerEventProcessLoop，该类会定时处理接收到的消息

    /**
     * The main event loop of the DAG scheduler.
     */
    override def onReceive(event: DAGSchedulerEvent): Unit = {
      val timerContext = timer.time()
      try {
        doOnReceive(event)
      } finally {
        timerContext.stop()
      }
    }

>收到消息以后，DAGScheduler由FinalRDD开始生成ResultStage，并寻找依赖关系中的ShuffleDependency，调用getOrCreateShuffleMapStage得到相应的ShuffleMapStage，形成ResultStage的parent Stage.
    注：RDD.dependency是指该RDD与父RDD的关系，dependency.rdd是指该依赖关系的父RDD





