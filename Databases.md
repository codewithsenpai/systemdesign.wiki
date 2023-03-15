* typically want to index by what you're going to query by e.g. if getting a person's followers, index by followers, so the data is grouped by that and becomes a range query to speed things up
* know B-trees and how they work
* know about master-slave, master-master replication
* know how to scale with read replicas
* know sharding and how to determine keys and look them up
  * user id number if we want a user to hit a particular same shard
  * try to avoid querying the shards
* scale reads with read replicas, scale writes with sharding