
* v3.1-2017
  * Rename the package-name from `com.a.eye.skywalking` to `org.skywalking.apm`. 
  * Official website: **www.skywalking.org**
  * New `groupId` and `artifactId`
```xml
<groupId>org.skywalking</groupId>
<artifactId>apm-*</artifactId>
```

* v3.0.1-2017
  * Improve performance of `Collector`.
  * Fix `preview-version` bug.

* v3.0-2017
  * New collector with analytical and cluster ability.
  * New trace data structure.
  * Support trace sampling.
  * [New UI](https://github.com/wu-sheng/sky-walking-ui), including cluster topological graph, trace query, exception/error trend.

* v2.3-2017
  * fix [#104](https://github.com/wu-sheng/sky-walking/issues/103)

* v2.2-2017
  * fix [#103](https://github.com/wu-sheng/sky-walking/issues/103)

* v2.1-2017
	* release a version following OpenTracing Spec
	* provide English doc as default. Also provide Chinese version on Gitbook or Wiki
	
* v2.0-2016
	* not dependency on Hadoop or HBase, easy to deploy or maintenance
	* support simple-cluster mode
	* support docker mode in single-server-instance
	* provide bridge mode lib to integrate data of system and tracer
                * support log framework(log4j, log4j2, logback) to output traceid in system log.
	* support more plugins
		* motan rpc framework