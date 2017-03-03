## Why list all tags and logging keys
Tables list all standard Span tags and logging keys in all supported components. Nearly all these tags and logging keys are used in analysis backend, so if you want to extend the plugins or use OpenTracing-toolkit to trace your application, this will become a good demo about how to tag and log.

## Special circumstances
### Catch an exception
- In sky-walking auto-instrumentation mechanism, if any span catches an exception(Throwable.class in Java), we assume this equals execution failure.
- In your own extend-plugins/manual-opentracing, this is another story. You can only log an exception, but do not process as an error.
- **Besides this section, this doc will not describe the error things, again, in other circumstances.**

Here is table about tags and error-logging keys:
- tags

| Span tag 名称 | Value(const)    |
|:--------------|:-----|
|error| `boolean:true`|

- error-logging keys

| Span log field 名称 | Value(const)   | Notes |
|:--------------------|:--------|:-------------------|
|event|`string:error`||
|error.kind| | `Throwable.getClass().getName()`|
|message| | `Throwable.getMessage()`|
|stack| | A stack trace in Java format. Something likes `e.printStackTrace()`|

