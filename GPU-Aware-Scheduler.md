I have implemented GPU-Aware Scheduler based on Resource-Aware Scheduler. The user can specify their gpu resource requirement when writing their topology and the system will carefully assign the tasks to the nodes such that the gpu resource requirement can be meet.

The source code is available at [here](https://github.com/wangli1426/gpu-aware-storm).

Now the user is able to specify the gpu resource usage of their bolts like this:
```java
    BoltDeclarer bolt1 = builder.setBolt("exclaim1", new ExclamationBolt(), 3).shuffleGrouping("word");
    // An instance of this bolt must be run on the node with gpu. This configure allows up to three instances of this
    // bolt to share the same gpu.
    bolt1.setGPULoad(30);

    BoltDeclarer bolt2 = builder.setBolt("exclaim2", new ExclamationBolt(), 1).shuffleGrouping("exclaim1");
    // An instance of this bolt uses gpu exclusively.
    bolt2.setGPULoad(100);
```


More details are available at [here](https://github.com/wangli1426/gpu-aware-storm/blob/master/examples/storm-starter/src/jvm/org/apache/storm/starter/GPUResourceAwareExampleTopology.java).

Any feedback is welcome.