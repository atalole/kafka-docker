docker-compose up -d

<!-- if needed then run  -->

<!-- docker exec -it kafka kafka-topics --create \
  --topic test-topic \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1 -->

<!-- docker exec -it kafka kafka-console-producer \
  --topic test-topic --bootstrap-server localhost:9092 -->
