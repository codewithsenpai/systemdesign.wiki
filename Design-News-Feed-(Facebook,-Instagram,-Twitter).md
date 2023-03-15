https://www.youtube.com/watch?v=wYk0xPP_P_8

![](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa2lSN2Q4Vzd1NXVNdVp2OTI4R0IyMGxUOTF5QXxBQ3Jtc0ttN1RqM2VNempjNmdxbmVpRVo3SVNzVnZ2ZjF1SzdMWVNzSkNrTUpyVURZeEl6OVd5QlFmVHhRN0xTbWlDVjRORlV0REJTTmNPOEEzZHhnbGNjU1ZES1AwWkJNRjlxcW9kODRVOTBlcjFacUZNaWdtTQ&q=https%3A%2F%2Fimgur.com%2F6TFkVL2&v=wYk0xPP_P_8)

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
