传统的ACID分别是什么

CAP 
1. Consistency 强一致性
2. Availability 可用性
3. Partition Tolerance 分区容错性

CAP只能3选2
  
一个分布式系统,不可能同时满足一致性,  可用性, 分区容错性

CA 单点集群, 满足一致性, 可用性的系统, 通常在可扩展性上不太强大
CP 满足一致性, 分区容忍的系统, 通常性能不是特别高
AP 满足可用性, 分区容忍性的系统, 通常对一致性要求低一些

CA RDBMS
CP MongoDB HBase Redis
AP CouchDB Cassandra DynamoDB Riak


P必须满足, 

