# topic 생성
bin/kafka-topics.sh --create --zookeeper localhost:3001 --replication-factor 3 --partitions 4 --topic test

# topic 확인
bin/kafka-topics.sh --describe --zookeeper localhost:3002 --topic test
bin/kafka-topics.sh --describe --zookeeper localhost:3003 --topic test

