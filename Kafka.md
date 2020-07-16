# Fundamentals
(With an emphasis on _fun_...and another emphasis on _mental_)

## Consumer Groups

* Each _consumer_ in a group can be assigned [0 -> p] partitions
* Each _partition_ can only be assigned to a single _consumer_ at a time
* _partition_ -> _consumer_ assignment is configurable

* Provides automatic load balancing of partitions and consumers in a group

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