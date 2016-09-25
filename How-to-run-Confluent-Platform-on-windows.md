Steps:
1) Start ZooKeeper Server.

From confluent-3.0.1\bin\windows directory run below command.
zookeeper-server-start.bat ..\..\etc\kafka\zookeeper.properties

2) Start Kafka Server.

kafka-server-start.bat ..\..\etc\kafka\server.properties

3) Start producer.

kafka-console-producer.bat --broker-list localhost:9092 --topic text.test

4) Start Consumer.

kafka-console-consumer.bat --topic text.test --from-beginning --zookeeper localhost:2181

5) Then start pumping messages from producer and you should receive it on consumer.





