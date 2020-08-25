# Fundamentals
(With an emphasis on _fun_...and another emphasis on _mental_)

## Consumer Groups

* Each _consumer_ in a group can be assigned [0 -> p] partitions
* Each _partition_ can only be assigned to a single _consumer_ at a time
* _partition_ -> _consumer_ assignment is configurable

* Provides automatic load balancing of partitions and consumers in a group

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