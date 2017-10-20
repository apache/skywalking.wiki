# Skywalking 3 Cross Process Propagation Headers Protocol
* Version 1.0

这是Skywalking3跨进程传输头协议第一个公开版本。Skywalking是一个偏向APM的分布式追踪系统，所以，为了提供服务端处理性能。头信息会比其他的追踪系统要更复杂一些。你会发现，这个头信息，更像一个商业APM系统，并且，一些商业APM系统的头信息，比我们的要复杂的多。所以，如果你希望开发或者贡献其他语言探针、或者JAVA探针的其他市县模式，请耐心阅读，并理解此协议内容。


# Header Item
* Header Name: `sw3`
* Header Value: 使用`|`分隔，包含以下内容

## Values
* Trace Segment Id

The trace segment is the unique id for the part of the distributed trace. Each id is only used in a single thread. The id includes three parts(Long), e.g. `"1.2343.234234234`
  1) The first one represents application instance id, which assigned by collector. (most likely just an integer value, would be helpful in protobuf)
  2) The second one represents thread id. (In Java most likely just an integer value, would be helpful in protobuf)
  3) The third one also has two parts
     1) A timestamp, measured in milliseconds
     2) A seq, in current thread, between 0(included) and 9999(included)
Trace segment，即分布式调用链片段。

If you are using other language, you can generate your own id, but make sure it is unique and combined by three longs.

* Span Id

An integer, unique in a trace segment. Start with 0;

* Parent Application Instance

The instance id of the parent node, e.g. for a server of RPC, this id is from the client application instance id.

* Entry Application Instance

The instance id of the entry application. e.g. A distributed trace `A->B->C`, the id is from `A`.

* Peer Host

The peer-host/peer-id from client side. e.g. client uses `182.14.39.1:9080` to access server, this ip:port is the peer host.

* Entry Span Operation Name of First Trace Segment

The operation name/id propagates from `Entry Application Instance`.

* Entry Span Operation Name of Parent Trace Segment

The operation name/id propagates from `Parent Application Instance`.

* Distributed Trace Id

The distributed trace id of the whole trace, if in a batch process, it comes from the trace of first batch producer. The rule is as same as `Trace Segment Id` with three Longs.