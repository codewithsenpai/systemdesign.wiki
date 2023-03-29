- https://www.youtube.com/watch?v=wYk0xPP_P_8
- https://www.youtube.com/watch?v=Ox-aXX2qekU
- https://www.youtube.com/watch?v=o5n85GRKuzk
- https://www.youtube.com/watch?v=L4fLlh3IGnc

![](https://i.imgur.com/6TFkVL2.jpeg)

- generate the news feed asynchronously precomputed for every user: pubsub message queue -> cluster/workers (Spark cluster) -> feed cache
  - so basically whenever someone makes a post, it async writes it to the news feed cache of all their followers

- fanout
  - precomputed push model for most users (for most people you want their news feed already there cause it's fast)
    - pros: fast, cons: wastes compute for inactive users, hot key for celebrities
  - on-demand pull model for people with a lot of friends or celebrities (you don't want to push out to tons of people)
    - pros: saves compute, no hot key cons: slow
  - use a message queue with fanout workers to write to a news feed cache
  - <post_id, user_id> mapping table for news feed keeps it minimal, hydrate using microservices 
- hot cache for most recent stuff, consistent hashing helps mitigate hot key problem 
- separate counters for likes

- services
  - fanout
  - news feed
- dbs
  - user db, post db
  - news feed cache
