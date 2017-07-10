* Dependency the toolkit, such as using maven or gradle
```xml
   <dependency>
      <groupId>org.skywalking</groupId>
      <artifactId>apm-toolkit-trace-context</artifactId>
      <version>${skywalking.version}</version>
   </dependency>
```
&nbsp;&nbsp;&nbsp;[ ![Download](https://api.bintray.com/packages/wu-sheng/skywalking/org.skywalking.apm-toolkit-trace-context/images/download.svg) ](https://bintray.com/wu-sheng/skywalking/org.skywalking.apm-toolkit-trace-context/_latestVersion)

* Use `TraceContext.traceId()` to retrieve the tracaId in any moment and anywhere.
```java
import org.skywalking.apm.toolkit.trace.TraceContext;
...

modelAndView.addObject("traceId", TraceContext.traceId());
```
_sample code only_