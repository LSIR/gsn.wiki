##Memory Usage Wrapper (_memory-usage_)
Periodically generates memory usage statistics. Current version gives information on Heap, non-heap and the number of objects awaiting finalization in the virtual machine running GSN.

Parameters:
* _sampling-rate_ is a numeric value indicating the sampling intervals in msec. (default 1000 which implies sampling the memory usage every 1 second)

Example:

```xml
<address wrapper="memory-usage">
  <predicate key="sampling-rate">1000</predicate>
</address>
<query>select HEAP,NON_HEAP,PENDING_FINALIZATION_COUNT,TIMED from wrapper</query>
```