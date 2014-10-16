##Replay wrapper (_replay_)
Parameters:
* _dbname_ is the name of the Database to replay from.
* _speed_ is an integer representing the relative speed of replaying. 1 implies replaying with the original speed, speed of 2 means replaying 2 times faster, ... 

```xml
<address wrapper="replay">
  <predicate key="dbname">gpsvs</predicate>  
  <predicate key="speed">1000000</predicate> 
</address>
<query>select * from wrapper</query>
```
