1. Dependency the toolkit, such as using maven or gradle
```xml
   <dependency>
      <groupId>com.a.eye</groupId>
      <artifactId>skywalking-toolkit-log4j-1.x</artifactId>
      <version>{project.release.version}</version>
   </dependency>
```

2. Config a layout
```properties
log4j.appender.CONSOLE.layout=com.a.eye.skywalking.toolkit.log.log4j.v1.x.TraceIdPatternLayout
```

3. set `[%x]` in `layout.ConversionPattern` 
```properties
log4j.appender.CONSOLE.layout.ConversionPattern=%d [%x] %-5p %c{1}:%L - %m%n
```

4. When you use `-javaagent` to active the sky-waking tracer, log4j2 will output **traceId**, if it existed. If the tracer is inactive, the output will be `TID: N/A`.