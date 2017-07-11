## 插件开发指南
本文档描述v3.2+ 插件开发方法、使用的API，以及注意事项

### 核心概念
#### 一. Span
Span是追踪系统中的通用概念（有时候被翻译成埋点），关于Span的定义，请参考[OpenTracing 中文版](https://github.com/opentracing-contrib/opentracing-specification-zh/blob/master/specification.md#opentracing数据模型)。
sky-walking作为OpenTracing的支持者，在核心实现中，按照Span的类型

1.1 EntrySpan
EntrySpan代表一个服务的提供方，即，服务端的入口点。它是每个Java对外服务的入口点。如：Web服务入口就是一个EntrySpan。

1.2 LocalSpan
LocalSpan代表一个普通的Span,代表任意一个本地逻辑块（或方法）

1.3 ExitSpan
ExitSpan也可以成为LeafSpan(sky-walking的早期版本中的称呼)，代表了一个远程服务的客户端调用。如：一次JDBC调用。

#### 二. ContextCarrier
分布式追踪要解决的一个重要问题，就是跨进程的问题，ContextCarrier的概念就是为了解决这种场景。

当发生一**次A->B**的网络调用时：
1. 需要在客户端生成(inject操作)ContextCarrier，并序列化成String
1. 将这个String加入RPC调用的正文（或HEAD）中，传递到服务端
1. 服务端收到后，转换为新的ContextCarrier
1. 通过提取操作（extract操作）建立关联

以HTTPComponent调用Tomcat为例：
1. 客户端（HTTPComponent端）
```java
        final ContextCarrier contextCarrier = new ContextCarrier();
        AbstractSpan span = null;
        String remotePeer = httpHost.getHostName() + ":" + httpHost.getPort();
        span = ContextManager.createExitSpan(url.getPath(), contextCarrier, remotePeer);

        httpRequest.setHeader(Config.Plugin.Propagation.HEADER_NAME, contextCarrier.serialize());
```

2. 服务端（Tomcat端）
```java
        HttpServletRequest request = (HttpServletRequest)allArguments[0];
        String tracingHeaderValue = request.getHeader(Config.Plugin.Propagation.HEADER_NAME);
        ContextCarrier contextCarrier = new ContextCarrier().deserialize(tracingHeaderValue);
        AbstractSpan span = ContextManager.createEntrySpan(request.getRequestURI(), contextCarrier);
```

#### 三. ContextSnapshot
除了跨进程的RPC调用，另外一种追踪的常见场景是跨线程，单由于跨现场场景的复杂性，我们使用OpenTracing-java的类似语义来处理跨线程问题。

### 核心API
#### 一. ContextManager
ContextManager提供了追踪相关操作的主入口

1. 创建EntrySpan
```java
public static AbstractSpan createEntrySpan(String operationName, ContextCarrier carrier)
```
通过服务名、跨进程传递的ContextCarrier，创建EntrySpan。

2. 创建LocalSpan
```java
public static AbstractSpan createLocalSpan(String operationName)
```
根据服务名（或方法名），创建LocalSpan

3. 创建ExitSpan
```java
public static AbstractSpan createExitSpan(String operationName, ContextCarrier carrier, String remotePeer)
```
根据服务名，跨进程传递的ContextCarrier（空容器）和远端服务地址（IP、主机名、域名 + 端口），创建ExitSpan

#### 二. AbstractSpan
AbstractSpan提供了Span内部，进行操作的各项API

```java
    /**
     * Set the component id, which defines in {@link org.skywalking.apm.network.trace.component.ComponentsDefine}
     *
     * @param component
     * @return the span for chaining.
     */
    AbstractSpan setComponent(Component component);

    /**
     * Only use this method in explicit instrumentation, like opentracing-skywalking-bridge.
     * It it higher recommend don't use this for performance consideration.
     *
     * @param componentName
     * @return the span for chaining.
     */
    AbstractSpan setComponent(String componentName);

    AbstractSpan setLayer(SpanLayer layer);

    /**
     * Set a key:value tag on the Span.
     *
     * @return this Span instance, for chaining
     */
    AbstractSpan tag(String key, String value);

    /**
     * Record an exception event of the current walltime timestamp.
     *
     * @param t any subclass of {@link Throwable}, which occurs in this span.
     * @return the Span, for chaining
     */
    AbstractSpan log(Throwable t);

    AbstractSpan errorOccurred();

    /**
     * Record an event at a specific timestamp.
     *
     * @param timestamp The explicit timestamp for the log record.
     * @param event the events
     * @return the Span, for chaining
     */
    AbstractSpan log(long timestamp, Map<String, ?> event);

    /**
     * Sets the string name for the logical operation this span represents.
     *
     * @return this Span instance, for chaining
     */
    AbstractSpan setOperationName(String operationName);
```
Span的操作语义和OpenTracing类似。

SpanLayer为我们的特有概念，如果是远程调用类的服务，请设置此属性，包括4个属性值
1. DB
1. RPC_FRAMEWORK，非HTTP类型的RPC框架，如：原生的DUBBO，MOTAN
1. HTTP
1. MQ

### 开发插件
#### 一. 简介
因为所有的程序调用都是基于方法的，所以插件实际上就是基于方法的拦截，类似面向切面变成AOP技术。sky-walking底层已经完成相关的技术封装，所以插件开发者只需要定位需要拦截的类、方法，然后结合上文中的追踪API，即可完成插件的开发。

#### 二. 拦截类型
根据Java方法，共有三种拦截类型
1. 拦截构造函数
1. 拦截实例方法
1. 拦截静态方法

我们将这三类拦截，分为两类，即：
1. 实例方法增强插件，继承ClassInstanceMethodsEnhancePluginDefine
1. 静态方法增强插件，继承ClassStaticMethodsEnhancePluginDefine

当然，也可以同时支持实例和静态方法，直接继承ClassEnhancePluginDefine。但是，这种情况很少。

#### 三. 实现自己的拦截器定义
我们以继承ClassInstanceMethodsEnhancePluginDefine为例（ClassStaticMethodsEnhancePluginDefine十分类似，不再重复描述），描述定义插件的全过程

1. 定义目标类名称
```java
protected String enhanceClassName()
```
指定需要拦截类的完整类名，请使用标准字符串，不要使用`*.class.getName()`(用户环境可能会引起ClassLoader问题)。

1. 定义构造函数拦截点
```java
protected ConstructorInterceptPoint[] getConstructorsInterceptPoints();

public interface ConstructorInterceptPoint {
    /**
     * Constructor matcher
     *
     * @return matcher instance.
     */
    ElementMatcher<MethodDescription> getConstructorMatcher();

    /**
     * @return represents a class name, the class instance must be a instance of
     * {@link org.skywalking.apm.agent.core.plugin.interceptor.enhance.InstanceConstructorInterceptor}
     */
    String getConstructorInterceptor();
}
```
