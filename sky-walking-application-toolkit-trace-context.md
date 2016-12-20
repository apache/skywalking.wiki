* Dependency the toolkit, such as using maven or gradle
```xml
   <dependency>
      <groupId>com.a.eye</groupId>
      <artifactId>skywalking-toolkit-trace-context</artifactId>
      <version>${skywalking.version}</version>
   </dependency>
```
&nbsp;&nbsp;&nbsp;[ ![Download](https://api.bintray.com/packages/wu-sheng/skywalking/com.a.eye.skywalking-toolkit-trace-context/images/download.svg) ](https://bintray.com/wu-sheng/skywalking/com.a.eye.skywalking-toolkit-trace-context/_latestVersion)

* Use `TraceContext.traceId()` to retrieve the tracaId in any moment and anywhere.
```java
import com.a.eye.skywalking.toolkit.trace.TraceContext;
...

modelAndView.addObject("traceId", TraceContext.traceId());
```
_sample code only_