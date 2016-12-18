# What's sky-walking application toolkit?
Sky-walking application toolkit a batch of library, provided by sky-walking tracer group. Using them, you can create a bridge between you application and sky-walking tracer. 

_**Most important**_, they will not trigger any runtime or performance issues for your application, even sky-walking tracer is not config, or no need at that moments. 

# What abilities does the toolkit provide?
For now (since 2.0-2016), it's a very new characteristic in sky-walking. So it only provide a basic ability, but very important.
* Allow the common open-source log components to output logs bounding traceid in the context. 
* Allow the get the trace of current context, in anywhere of the application code.

So, we provide three application toolkit: toolkit-log4j-1.x, toolkit-log4j-2.x and toolkit-logback-1.x . All you needs are dependency and config. 