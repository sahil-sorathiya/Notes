# What is Kafka

It is not a simple ***Queue***.

**Queue (RabbitMQ / AWS SQS)** : Message produced once, consumed once. (Exact once delivery)

**Pub-Sub (Kafka)** : Message produceed once, consumed multiple times. (Atleast once delivery)

> RabbitMQ initially desined as Queue, but later it introduced Pub-Sub also, which made RabbitMQ really complex. But Kafka on the other hand is a Pub-Sub by design.

Kafka is an **distributed** event streaming system used to collect, store and process real-time data streams at **scale**.

Basically it manages a **collection** of **Immutable append only durable logs**.

# Usecases

- Ditributed Logging
- Stream Processing
- Pub-Sub Messaging

# Event

Event in kafka is an *immutable* entity. Once produced you cannot change it.

Just like writing something on a paper with pencil can be an event. One can argue that we can erase the text using an eraser, then why it is considered immutable?
Point to note here is, while erasing, you are not changing event of writing text on a paper using a pencil. Erasing will be registered as another event.

Event is mainly a key-value pair.

- Key: It is not like primary key of DBs. It need *not to be unique* and can be *null* also.
- Value: Value can be data of any type.

Each event is a log in kafka and each log will be stored in some file on a disk managed by FS of OS.

The simplicity of the log as a primary data structure and the immutability of the contents in it are keys to kafka's success as a critical component in the modern infrastructure. They enable us to make a number of simplifying assumptions in other parts of the system.

# How Kafka manages *collection of logs*

## Topic

Topic is a named container for similar events. Systems may contains lots of topics. Duplication of data between topics is also possible. 

Topic also allows to specify *retention policy* for logs that goes into it. It can be 1 minute, 1 hour, 1 year or infinite.

## Partitions

Kafka is a distributed system.

Also it is not solving the problem:

> How do I store 1 TB data?

it's trying to solve:

> How do I continuously read and write millions of events per second?

Considering each topic is a one giant log, it will bottleneck at scale where thousands of producers and consumers are there on the system.

So to achieve high throughput efficiency using parallelism, kafka further divides each topic into multiple partitions.

The partition that event is routed to is based on the key of that message. If key is present then it will use *constitent hashing*. If key is null then it will use *round-robin*. 

**So for non-null keys, kafka guarentees that same keys will always end up stored in a same partition and are always in order they arrived within partition.**

Partitions are append only non-indexed structures. To access event from any partition you need to *seek* at offset and then sequencially traverse all the logs.

Partition size is still bounded by largest sized node in the system. So we need to carefully define number of partitions and keys that will be used to distribute events while designing the system itself.

Increasing or descreasing the number of partitions on running system will definitely lead to inconsistency in the event distribution. Existing events remains in the old partitions. while newer keys will get redirected to other partitions. This is violation of fundamental assumption of ***same keys will always be found on same partition***.

# Kafka Components

## Broker

An computer, instance, or container running the Kafka process. Each will have open public TCP socket (IP:9092 by default) where producer or consumer will connect to. Each brocker manage partitions, their replication and handle read/write requests.

Instead of HTTP, Kafka uses its own binary application level protocol called "Kafka Protocol" on top of TCP to achieve high throughput and low latency.

## Producer

> Produces the event and send it to broker to publish in a particular topic.

> Gets partition id in return where event get stored.

## Consumer

> One consumer can consume multiple partitions, but a particular partition must be consumed by only one consumer.

> Consumer will save the offset till which it consumed for each partition it is consuming.

## Consumer Group

> A partition can be assigned to only one consumer within a given consumer group.

> 

> Maximum number of consumers in a consumer group are number of partition the topic has.

> Put all consumers in one consumer group and now each partition will act like a Queue.

> Put each consumer it its own unique group and now system will act like a Pub-Sub.

# Kafka Fault Tolerance

> Replicates each partition into multiple brokers

> Make one partition as a Leader parition. Others act as a Follower.

> One broker of topic "Poems" with two partitions can have Partition-0 as a Leader and Partition-1 as a Follower. That means there will be some other brocker which has Partition-1 as a Leader. So all Leader may never gets down at once.

> But then who will keep the info about leaders of partitions and where they are?? Meet,

## ZooKeeper (Deprecated)

> ***The Biggest Disaster in Kafka.***



# Additional

Methods to produce data to a kafka topic
1. Producer API from your application
2. Kafka Connect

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