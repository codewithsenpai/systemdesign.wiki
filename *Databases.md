- there should almost always be a cache in front of a db query
- typically want to index by what you're going to query by e.g. if getting a person's followers, index by followers, so the data is grouped by that and becomes a range query to speed things up
- know B-trees and how they work
- know about master-slave, master-master replication
- know how to scale with read replicas
- know sharding and how to determine keys and look them up
  - user id number if we want a user to hit a particular same shard
  - try to avoid querying the shards
  - try to avoid querying multiple shards and grouping them if possible (usually the bottleneck)
- scale reads with read replicas, scale writes with sharding

LSM tree vs B tree
- https://www.youtube.com/watch?v=I6jB0nM9SKU&ab_channel=ByteByteGo
- https://www.youtube.com/watch?v=wxcCHvQeZ-U&ab_channel=InfoQ
- https://www.youtube.com/watch?v=4z7-SrDiBoU&ab_channel=EngineeringwithNisha