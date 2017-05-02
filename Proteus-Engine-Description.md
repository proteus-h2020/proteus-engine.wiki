## Build Proteus-Engine

You can build Proteus-Engine similar to Apache Flink:

```cd proteus-engine```

```mvn clean install -DskipTests
```

## Hybrid Computation

We implemented SideInput which allows performing hybrid computation including
stream and batch sources. Please have a look at [1] which shows a test-case
on how to use the SideInput.


## References

[1] https://github.com/proteus-h2020/proteus-engine/blob/proteus-dev/flink-streaming-java/src/test/java/org/apache/flink/streaming/api/DataStreamTest.java
     
