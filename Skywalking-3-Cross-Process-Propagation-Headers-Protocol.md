# Skywalking 3 Cross Process Propagation Headers Protocol
* Version 1.0

This is the first open edition about `Skywalking 3 Cross Process Propagation Headers Protocol`. The skywalking is more likely an APM system, rather than normal distributed tracing system. The Headers is much more complex than them in order to improving analysis performance of collector. You can find many similar mechanism in other commercial APM system.(Some even much more complex than us)

# Header Item
* Header Name: `sw3`
* Header Value: Split by `|`, the parts are following.

## Values
* Trace Segment Id
* Span Id
* Parent Application Instance
* Entry Application Instance
* Peer Host
* Entry Span Operation Name of First Trace Segment
* Entry Span Operation Name of Parent Trace Segment
* Distributed Distributed Trace Id