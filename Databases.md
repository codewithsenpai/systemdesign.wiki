* typically want to index by what you're going to query by e.g. if getting a person's followers, index by followers, so the data is grouped by that and becomes a range query to speed things up
* know B-trees and how they work
* know about master-slave, master-master replication
* know how to scale with read replicas
* know sharding and how to determine keys and look them up
* scale reads with read replicas, scale writes with sharding