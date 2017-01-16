* 使用 maven 和 gradle 依赖相应的工具包
```xml
   <dependency>
      <groupId>com.a.eye</groupId>
      <artifactId>skywalking-toolkit-trace-context</artifactId>
      <version>${skywalking.version}</version>
   </dependency>
```
&nbsp;&nbsp;&nbsp;[ ![Download](https://api.bintray.com/packages/wu-sheng/skywalking/com.a.eye.skywalking-toolkit-trace-context/images/download.svg) ](https://bintray.com/wu-sheng/skywalking/com.a.eye.skywalking-toolkit-trace-context/_latestVersion)

* 随时使用 `TraceContext.traceId()` API，在应用程序的任何地方获取traceId.
```java
import com.a.eye.skywalking.toolkit.trace.TraceContext;
...

modelAndView.addObject("traceId", TraceContext.traceId());
```
_示例代码，仅供参考_