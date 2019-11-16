Starting Apache Kafka (Windows)
----
[Quickstart](https://kafka.apache.org/quickstart)

1. Start zookeeper first

kafka\bin\windows

λ zookeeper-server-start.bat ../../config/zookeeper.properties

Result ->

[2019-11-16 11:00:24,077] INFO binding to port 0.0.0.0/0.0.0.0:2181 (org.apache.zookeeper.server.NIOServerCnxnFactory)

2. Start Kafka

D:\kafka_2.12-2.3.0\bin\windows

λ kafka-server-start ..\..\config\server.properties

Result ->

[2019-11-16 11:37:41,199] INFO [KafkaServer id=0] started (kafka.server.KafkaServer)

3. Create topic

D:\kafka_2.12-2.3.0\bin\windows

λ kafka-topics.bat --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic TOPIC_NAME

