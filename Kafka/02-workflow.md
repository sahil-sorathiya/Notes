Let's walk through the exact lifecycle of a Kafka message, from producer → broker → topic partition → consumer.

Assume:

Topic: jokes
Partitions: 3
Replication Factor: 3

Broker1 = Leader of Partition 0
Broker2 = Follower
Broker3 = Follower

Producer sends:
Key = user123
Value = "Why did the chicken cross the road?"

Step 1: Producer Creates Record

Producer application creates a record:

ProducerRecord(
    topic="jokes",
    key="user123",
    value="Why did the chicken cross the road?"
)


Internally Kafka stores much more metadata:

Topic      : jokes
Partition  : ?
Offset     : ?
Timestamp  : 1726470000
Key        : user123
Value      : Why did the chicken cross the road?
Headers    : optional


Notice partition and offset are not assigned yet.

Step 2: Producer Finds Partition Leader

Producer does not blindly send to any broker.

First it asks Kafka:

Which broker is leader for topic jokes?


Kafka returns metadata:

Partition 0 -> Broker1
Partition 1 -> Broker2
Partition 2 -> Broker3


Producer caches this metadata.

Step 3: Partition Selection

Kafka must decide which partition gets the message.

If Key Exists

Kafka hashes the key:

hash("user123") % 3


Suppose result:

0


Message goes to:

jokes-partition-0


This guarantees:

user123 -> Partition 0
user123 -> Partition 0
user123 -> Partition 0


always (assuming partition count doesn't change).

That's how Kafka preserves ordering for the same key.

If Key is Null

Kafka uses sticky partitioning.

Example:

Msg1 -> P0
Msg2 -> P0
Msg3 -> P0
Msg4 -> P2
Msg5 -> P2


to improve batching efficiency.

Step 4: Producer Sends Request

Producer sends ProduceRequest to leader broker.

Producer
    |
    | ProduceRequest
    v
Broker1 (leader of P0)


Request contains:

Partition: 0
Record Batch:
    message1
    message2
    message3


Kafka batches multiple records together for throughput.

Step 5: Leader Appends to Log

Broker1 receives request.

It appends record to the end of partition log.

Before:

Offset 0
Offset 1
Offset 2


After append:

Offset 0
Offset 1
Offset 2
Offset 3  <- new message


Kafka topics are essentially append-only log files.

Step 6: Replication to Followers

Partition has RF=3.

Current state:

Leader   Broker1
Follower Broker2
Follower Broker3


Leader sends data to followers.

Broker1
  |
  +-------> Broker2
  |
  +-------> Broker3


Followers fetch continuously.

After replication:

Broker1: M0 M1 M2 M3
Broker2: M0 M1 M2 M3
Broker3: M0 M1 M2 M3

Step 7: Acknowledgement

Depends on producer settings.

acks=0
Producer sends
No reply expected


Fastest but risky.

acks=1
Leader writes
Leader replies ACK


Followers may still be behind.

acks=all
Leader writes
Followers replicate
Then ACK


Sequence:

Producer
   |
   v
Leader Write
   |
   v
Followers Replicate
   |
   v
Leader ACK


Most durable.

Step 8: Message Becomes Committed

Suppose all ISR replicas have message up to offset 3.

Kafka marks:

High Watermark = 3


Now offset 3 is committed.

Consumers normally read only committed records.

Step 9: Consumer Joins Consumer Group

Consumer starts.

Consumer Group = joke-readers


Kafka assigns partitions.

Example:

Topic has:
P0
P1
P2

Consumers:
C1
C2


Assignment:

C1 -> P0,P1
C2 -> P2


Only one consumer in a group can consume a partition.

Step 10: Consumer Polls Broker

Consumer repeatedly calls:

poll()


Internally:

Consumer -> FetchRequest
Broker -> FetchResponse


Consumer says:

Give me records from
Partition 0
starting offset 3


Broker responds:

Offset 3
Value: Why did the chicken cross the road?

Step 11: Consumer Processes Message

Application code runs:

for(record : records)
{
    process(record);
}


Example:

Received Joke:
Why did the chicken cross the road?

Step 12: Offset Commit

Consumer must remember progress.

After successful processing:

Consumed up to Offset 3


Offset gets committed.

Kafka stores:

Group: joke-readers
Partition: 0
Offset: 4


Notice:

Offset 4


not 3.

Meaning:

Next read should start from 4.

If Consumer Crashes?

Example:

Consumed offset 3
Did not commit
Crash


After restart:

Reads offset 3 again


Duplicate processing may happen.

Kafka provides:

At-Least-Once


by default.

Complete Flow Diagram
+------------+
| Producer   |
+------------+
       |
       | ProduceRequest
       v
+------------------------+
| Leader Broker (P0)     |
+------------------------+
       |
       | Replication
       +--------+
       |        |
       v        v
+---------+ +---------+
|Follower | |Follower |
|Broker2  | |Broker3  |
+---------+ +---------+
       |
       | ACK
       v
+------------+
| Producer   |
+------------+

       |
       | FetchRequest
       v

+------------------------+
| Leader Broker (P0)     |
+------------------------+
       |
       | Records
       v
+------------+
| Consumer   |
+------------+
       |
       | Commit Offset
       v
Kafka stores consumer position

The most important thing to understand

A Kafka topic is not a queue where messages disappear after consumption.

The message remains in the partition log:

Offset 0
Offset 1
Offset 2
Offset 3


even after consumers read it.

Consumers only maintain their own position (offset).

So:

Producer writes once
Consumer A reads
Consumer B reads
Consumer C reads


All can independently read the same stored message because Kafka is fundamentally a distributed commit log, not a traditional queue.