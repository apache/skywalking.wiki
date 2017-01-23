# What's sky-walking application toolkit?
Sky-walking application toolkit is a batch of library, provided by sky-walking tracer group. Using them, you can create a bridge between you application and sky-walking tracer. 

_**Most important**_, they will not trigger any runtime or performance issues for your application, whether sky-walking tracer is active or not. 

# What abilities does the toolkit provide?
For now (since 2.0-2016), it's a very new characteristic in sky-walking. So it only provide a basic ability, but very important.
* Allow the common open-source log components to output logs bounding traceid in the context. 
* Allow to get the traceId of current context, in anywhere of the application code.

So, in 2.0-2016, we provide four application toolkit: toolkit-log4j-1.x, toolkit-log4j-2.x, toolkit-logback-1.x and toolkit-trace-context. All you needs are dependency and config. 

In 2.1-2017, I bring skywalking to join the opentracing `Supported Tracers` list. As your applications or any frameworks, which support opentracing, use OpenTracing API to create span, tag and log, then you can see them in distributed traces.

_**Notice**: all toolkits library is on bitray.com/jcenter. And make sure their version should be as same as the tracer's version._