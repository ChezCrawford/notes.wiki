# Fundamentals
(With an emphasis on _fun_...and another emphasis on _mental_)

## Consumer Groups

* Each _consumer_ in a group can be assigned [0 -> p] partitions
* Each _partition_ can only be assigned to a single _consumer_ at a time
* _partition_ -> _consumer_ assignment is configurable

* Provides automatic load balancing of partitions and consumers in a group

### Balancing
* _Rebalance_: the process of assigning partitions to consumers in a group
* Occurs when a new consumer is added to a group, a consumer is shut down, etc.
* Small window of time when all consumers are unable to consume

* Consumers send _heartbeats_ to a particular broker designated as the _group coordinator_
* Heartbeats are sent during polling, commit, and sometimes as a separate operation

* `session.timeout.ms` - Amount of time a consumer can be out of contact with the brokers while still considered alive
* `heartbeat.interval.ms` - How frequently the client / consumer will send a heartbeat to the group coordinator
* heartbeat is usually set to 1/3 the session timeout

## Delivery Guarantees
### Idempotence
When enabled, same message sent by a producer will only be written to the log a single time

### Transactions
Atomic writes across multiple partitions

Producers produce to topics using a new transactional API
Consumers read from topics using an isolation level

How
Each batch of messages contain a sequence number which the broker uses to dedupe

# Useful Commands
### Produce Messages with Keys
```
./kafka-console-producer.sh --broker-list localhost:9092 \
  --topic my_topic \
  --property "parse.key=true" --property "key.separator=:" < input.txt
```

### Get Earliest Offset in Topic
```
./kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic my_topic --time -2
```

# Additional Reading
* [The Kafka Protocol](https://cwiki.apache.org/confluence/display/KAFKA/A+Guide+To+The+Kafka+Protocol)
* https://github.com/wurstmeister/kafka-docker/wiki/Connectivity