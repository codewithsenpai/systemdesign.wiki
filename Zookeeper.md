if have a big cluster like a bunch of Redis nodes or web servers or dbs or whatever where we need sharding and coordination
need a way to coordinate between nodes
and  amaster coordinate other nodes
zookeeper maintains config every node in cluster
and helps elect a master
and also can be used to name servers automatically
and keeps track of online/offline based on