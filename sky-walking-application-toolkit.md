# What's sky-walking application toolkit?
Sky-walking application toolkit is a batch of libraries, provided by sky-walking APM group. Using them, you have a bridge between your application and sky-walking APM agent. 

_**Most important**_, they will not trigger any runtime or performance issues for your application, whether sky-walking tracer is active or not. 

# What does bridge mean?
As you known, skywalking agent run by -javeagent VM parameter. So you definitely don't need to change even a single line of your codes. But in some cases, you want to do interop with tracing/APM system. This is the moment you want to use application toolkit. 
e.g.
1. Integrate trace context(traceId) into your log. [Log4j](https://github.com/wu-sheng/sky-walking/wiki/sky-walking-application-toolkit-log4j-1.x), [Log4j2](https://github.com/wu-sheng/sky-walking/wiki/sky-walking-application-toolkit-log4j-2.x) or [Logback](https://github.com/wu-sheng/sky-walking/wiki/sky-walking-application-toolkit-logback-1.x)
1. Use CNCF OpenTracing for manually instrumentation [OpenTracing Tracer](https://github.com/wu-sheng/sky-walking/wiki/sky-walking-application-toolkit-trace)
1. Use Skywalking annotation and interop APIs. [Use Trace-Context](https://github.com/wu-sheng/sky-walking/wiki/sky-walking-application-toolkit-trace)
1. 


_**Notice**: all toolkits library is on bitray.com/jcenter. And make sure their version should be as same as the tracer's version._