    要想做上层的优化，基础很重要。上层再复杂的对象类型也是由scala或java语言里面基础的数据类型组成。数据要运行势必要加载到内存，而且很多时候需要存储在内存中，用来加速程序的运行速度。那么，语言里面的容器类就登场了，容器选择的是否合适很影响程序的性能。要进行正确的选择，就要知己知彼。既要知道容器内存放数据的规模，你要对容器里的数据执行什么操作，还要知道容器的构建和各种方法执行的原理和效率，才能选择合适的容器类，避免因容器选择不当造成的性能损失。
    一、java容器 [https://juejin.im/post/5ad40593f265da23750759ad]
    先看大类，分为两种collection和Map，这两者是并行的，不要弄错哦。不能存储基本数据类型。
    collection：
      List：有序
         ArrayList:底层数据结构是数组，允许元素重复和Null，非同步，扩容为原来的0.5倍
         LinkedList:底层数据结构是双向链表
         Vector:底层数据结构是数组，允许元素重复和Null，与ArrayList相同，区别是同步的，扩容为原来的一倍
      Set:无序，因为底层是map
       HashSet: 底层实现是HashMap，数据为key，value为空对象，会同时用==和equals判断Hashcode和key值，保证元素不重复
          LinkedHashSet: 底层实现是LinkedHashMap。不允许元素重复
       TreeSet:
          
     Map:无序
       HashMap:非同步，允许Null，
          LinkedHashMap: 不允许key重复
       TreeMap:
       ConcurrentHashMap:
       Hashtable:同步，不允许Null
     Map的底层实现原理是什么？？？？ 
![java容器总结](https://user-gold-cdn.xitu.io/2018/4/16/162cc35a910dc958?imageslim)

    二、scala容器




     三、内存占用
     四、性能对比
     java篇
测试代码：

     public static void main(String[] args) {
        int count = 100000;
        ArrayList aL = new ArrayList<Integer>();
        LinkedList lL = new LinkedList<Integer>();
        while (count > 0) {
            aL.add(count);
            lL.add(count);
            count --;
        }

        long t1 = System.currentTimeMillis();
        aL.remove(new Integer(count/2));
        long t2 = System.currentTimeMillis();
        lL.remove(new Integer(count/2));
        long t3 = System.currentTimeMillis();
        System.out.println("t1 :" + t1 + "\n" + "t2: " + t2 + "\n" + "t3: " + t3);
        System.out.println("ArrayList remove last index time: " + (t2 - t1));
        System.out.println("LinkedList remove last index time: " + (t3 - t2));

    }

   t1 :1575704137240
   t2: 1575704137243
   t3: 1575704137245
   ArrayList remove last index time: 3
   LinkedList remove last index time: 2

将count设置为1000000，

   t1 :1575705026105
   t2: 1575705026129
   t3: 1575705026194
   ArrayList remove last index time: 24
   LinkedList remove last index time: 65

    将count设置为百万千万级别时，无论是删除中间数据还是末尾数据，LinkedList花费的时间更多。因为LinkedList遍历的速度要慢，即使ArrayList要进行数组复制。所以数据量达到一定级别还是ArrayList要快。










