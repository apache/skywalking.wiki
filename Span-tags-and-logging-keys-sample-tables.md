## Why list all tags and logging keys
Tables list all standard Span tags and logging keys in all supported components. Nearly all these tags and logging keys are used in analysis backend, so if you want to extend the plugins or use OpenTracing-toolkit to trace your application, this will become a good demo about how to tag and log.

## Special circumstances
### Catch an exception
- In sky-walking auto-instrumentation mechanism, if any span catches an exception(Throwable.class in Java), we assume this equals execution failure.
- In your own extend-plugins/manual-opentracing, this is another story. You can only log an exception, but do not process as an error.
- **Besides this section, this doc will not describe the error things, again, in other circumstances.**

Here is table about tags and error-logging keys:
- tags

| Span tag | Value(const)    |
|:--------------|:-----|
|error| `boolean:true`|

- error-logging keys

| Span log field | Value(const)   | Notes |
|:--------------------|:--------|:-------------------|
|event|`string:error`||
|error.kind| | `Throwable.getClass().getName()`|
|message| | `Throwable.getMessage()`|
|stack| | A stack trace in Java format. Something likes `e.printStackTrace()`|

## Example Span tags of plugins
### Tomcat
Here is table about span tags of Tomcat plugin

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Tomcat`|
|span.layer| `string:http`|
|span.kind| `string:server`|
|status_code| `int:200`|
|url| `string:http://localhost:8080/portal`|


### Motan
Here is table about span tags of Motan plugin

- Tags of provider span

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Motan`|
|span.layer| `string:rpc`|
|span.kind| `string:server`|

- Tags of consumer span

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Motan`|
|span.layer| `string:rpc`|
|span.kind| `string:client`|
|peer.host| `string:192.168.1.8`|
|peer.port| `int:8002`|
|url| `string:motan://192.168.1.8:8002/default_rpc/com.a.eye.skywalking.test.cache.CacheService/1.0/referer`|

- Tags of open tracing span ()

| Span tag | Value(const)    |
|:--------------|:-----|
|requestId| `string:1560920164350820357`|

### Jedis
Here is table about span tags of jedis plugin

- Tags of single redis server

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Redis`|
|span.layer| `string:db`|
|db.type| `string:Redis`|
|db.statement (optional) | `string:get test`|
|peer.host| `string:127.0.0.1`|
|peer.port| `int:6379`|

- Tags of redis cluster

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Redis`|
|span.layer| `string:db`|
|db.type| `string:Redis`|
|db.statement (optional) | `string:set test`|
|peers| `string:127.0.0.1:6379;127.0.0.1:16379;`|

### HttpClient
Here is table about span tags of HttpClient plugin

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:HttpClient`|
|span.layer| `string:http`|
|span.kind| `string:client`|
|status_code| `int:200`|
|peer.host|`string:192.168.1.8`|
|peer.port|`int:20880`|
|url|`string:http://192.168.1.8/persistence/quary`

### Dubbo
Here is table about span tags of Dubbo plugin

- Tags of provider span

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Dubbo`|
|span.layer| `string:rpc`|
|span.kind| `string:server`|

- Tags of consumer span

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Dubbo`|
|span.layer| `string:rpc`|
|span.kind| `string:client`|
|peer.host| `string:192.168.1.8`|
|peer.port| `int:20880`|
|url| `string:rest://192.168.1.8:20880/default_rpc/com.a.eye.skywalking.test.persistence.PersistenceService.query(String)`|


### Mysql
Here is table about span tags of Mysql plugin

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:Mysql`|
|span.layer| `string:db`|
|span.instance| `string:skywalking-test`|
|db.type| `string:sql`|
|db.statement (optional) | `string:SELECT id, CACHE_VALUE, CACHE_KEY FROM CACHE_TABLE WHERE CACHE_KEY = ?`|
|peer.host| `string:127.0.0.1`|
|peer.port| `int:3307`|


### H2
Here is table about span tags of H2 plugin

| Span tag | Value(const)    |
|:--------------|:-----|
|component| `string:H2`|
|span.layer| `string:db`|
|span.instance| `string:dataSource`|
|db.type| `string:sql`|
|db.statement (optional) | `string:SELECT id, CACHE_VALUE, CACHE_KEY FROM CACHE_TABLE WHERE CACHE_KEY = ?`|
|peer.host| `string:localhost`|
|peer.port| `int:-1`|
