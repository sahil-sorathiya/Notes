# What is Kafka

It is not a simple ***Queue***.

**Queue (RabbitMQ / AWS SQS)** : Message produced once, consumed once. (Exact once delivery)

**Pub-Sub (Kafka)** : Message produceed once, consumed multiple times. (Atleast once delivery)

> RabbitMQ initially desined as Queue, but later it introduced Pub-Sub also, which made RabbitMQ really complex. But Kafka on the other hand is a Pub-Sub by design.

Kafka is an **distributed** event streaming system used to collect, store and process real-time immutable data streams at **scale**.

Basically it manages a **collection** of **Immutable append only durable logs (events)**.

It is very well suited for the applications that are producing & consuming immutable data (events).

Kafka is known for very high throughput, processing 1M+ Messages per second ideally although the real thoughput depends on many other things also like messsage size etc.

# Usecases

- Ditributed Logging
- Stream Processing
- Pub-Sub Messaging

# Event

Event in kafka is an *immutable* entity. Once produced you cannot change it.

Just like writing something on a paper with pencil can be an event. One can argue that we can erase the text using an eraser, then why it is considered immutable?
Point to note here is, while erasing, you are not changing event of writing text on a paper using a pencil. Erasing will be registered as another event.

Event is mainly a key-value pair with other metadata.

- Key: It is not like primary key of DBs. It need *not to be unique* and can be *null* also.
- Value: Value can be data of any type.

Each event is a log in kafka and each log will be stored in some file on a disk managed by FS of OS.

The simplicity of the log as a primary data structure and the immutability of the contents in it are keys to kafka's success as a critical component in the modern infrastructure. They enable us to make a number of simplifying assumptions in other parts of the system.

# How Kafka manages *collection of logs*

## Topic

Topic is a named container for similar events. Systems may contains lots of topics.

Very simplified, a topic is similar to a folder in a filesystem, and the events are the files in that folder.

To make your data fault-tolerant and highly-available, every topic can be replicated , even across geo-regions or datacenters, so that there are always multiple brokers that have a copy of the data just in case things go wrong, you want to do maintenance on the brokers, and so on. A common production setting is a replication factor of 3, i.e., there will always be three copies of your data. This replication is performed at the level of topic-partitions.

Topic also allows to configure *retention policy* for events that goes into it. It can be 1 minute, 1 hour, 1 year or infinite.

## Partitions

Kafka is a distributed system.

Also it is not solving the problem:

> How do I store 1 TB data?

it's trying to solve:

> How do I continuously read and write millions of events per second?

Considering each topic is a one giant log, it will bottleneck at scale where thousands of producers and consumers are there on the system.

So to achieve high throughput efficiency using parallelism, kafka further divides each topic into multiple partitions.

The partition that event is routed to is based on the key of that message. If key is present then it will use *constitent hashing*. If key is null then it will use *round-robin*. 

**So for non-null keys, kafka guarentees that same keys will always end up stored in a same partition. (assuming number of partitions will not change throughout the execution).**

**Kafka also guarantees that any consumer of a given topic-partition will always read that partition’s events in exactly the same order as they were written.**

Partitions are append only non-indexed structures. To access event from any partition you need to *seek* at offset and then sequencially traverse all the logs.

Partition size is still bounded by largest sized node in the system. So we need to carefully define number of partitions and keys that will be used to distribute events while designing the system itself.

Increasing or descreasing the number of partitions on running system will definitely lead to inconsistency in the event distribution. Existing events remains in the old partitions. while newer keys will get redirected to other partitions. This is violation of fundamental assumption of ***same keys will always be found on same partition***.

# Kafka Components

## Broker

One system can have multiple brockers.

An computer, instance, or container running the Kafka process. Each will have open public TCP socket (IP:9092 by default) where producer or consumer will connect to. Each brocker manage partitions, their replication and handle read/write requests.

Instead of HTTP, Kafka uses its own binary application level protocol called "Kafka Protocol" on top of TCP to achieve high throughput and low latency.

## Producer

Produces the event and send it to broker to publish in a particular topic.

First it goes to one broker, ask that brocker to send leader info data for particular topic.

Gets data about leader and followers for all partitions of the topic.

Hash the key and determine partition for the message.

Sends request to the leader with ack=n.

if,

- ack = 0, no ack required from brocker
- ack = 1, leader writes and send ack
- ack = 1 < n < replication factor, send ack if n- replicas updated
- ack = all, send ack only after all replicas updated

## Consumer

One consumer can consume multiple partitions, but a particular partition must be consumed by only one consumer.

Consumer will save the offset till which it consumed for each partition it is consuming.

Suppose all ISR replicas have message up to offset 3. kafka marks High Watermark = 3. Now offset 3 is committed. Consumers normally read only committed records.

## Consumer Group

A group of consumers for any topic, consumers can be added and removed dynamically at run time in Consumer Group.

A partition can be assigned to only one consumer within a given consumer group.

Maximum number of consumers in a consumer group are number of partition the topic has.

Put all consumers in one consumer group and now each partition will act like a Queue.

Put each consumer it its own unique group and now system will act like a Pub-Sub.

# Kafka Fault Tolerance

Replicates each partition into multiple brokers

Make one partition as a Leader parition. Others act as a Follower.

One broker of topic "Poems" with two partitions can have Partition-0 as a Leader and Partition-1 as a Follower. That means there will be some other brocker which has Partition-1 as a Leader. So all Leader may never gets down at once.

But then who will keep the info about leaders of partitions and where they are?? Meet,

## ZooKeeper (Deprecated)

> ***The Biggest Disaster in Kafka.***



# Additional

Methods to produce data to a kafka topic
1. Producer API from your application
2. Kafka Connect

## Kafka Connect (External Systems -> Topics or Topics -> External Systems)

The Kafka Connect API to build and run reusable data import/export connectors that consume (read) or produce (write) streams of events from and to external systems and applications so they can integrate with Kafka. For example, a connector to a relational database like PostgreSQL might capture every change to a set of tables. However, in practice, you typically don’t need to implement your own connectors because the Kafka community already provides hundreds of ready-to-use connectors.

## Kafka Streams (Topics -> Topics)

The Kafka Streams API is used to implement stream processing applications and microservices. It provides higher-level functions to process event streams, including transformations, stateful operations like aggregations and joins, windowing, processing based on event-time, and more. Input is read from one or more topics in order to generate output to one or more topics, effectively transforming the input streams to output streams.

## Problem with Kafka

No inbuild support for exactly once delivery

1. Producer sends event
2. Brocker stored it
3. Brocker sent ack
4. Ack lost
5. Producer again sends event thinking it didn't reached at brocker
6. Brocker appends it again.
7. That's became atleast once delivery

### Soln

1. Make producer Idempotent (enable.idempotence=true - default since Kafka 3.0)