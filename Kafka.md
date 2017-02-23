# Kafka 는?
LinkedIn 에서 개발된 분산 메시징 시스템

# Kafka Cluster With Zookeeper

![kafka-구성](http://mmlac-blog.s3.amazonaws.com/2013/09/Three-Node-Kafka-Infrastructure.jpg)

Broker 는 topic 을 기준으로 메시지를 관리한다.

Producer 는 topic 의 메시지를 Broker 에게 전달하여 쌓고, topic 을 구독하는 Consumer 가 메시지를 가져가서 처리한다.

TPS 매우 우수

메시지를 기본적으로 메모리에 저장하지 않고 파일시스템에 저장한다.(Zero-Copy)


# Performance
## Producer
![](http://cfile27.uf.tistory.com/image/23441B445509177A1F0983)
## Consumer
![](http://cfile21.uf.tistory.com/image/217D7945550917BD0BA936)

# zookeeper 클러스터 구축

### zookeeper 데이터 디렉터리 생성
mkdir zookeeper

mkdir zookeeper/3001

mkdir zookeeper/3002

mkdir zookeeper/3003

### zookeeper 1번 인스턴스 설정
cp config/zookeeper.properties config/zookeeper-3001.properties


vi config/zookeeper-3001.properties

dataDir=/Users/1500136/Downloads/kafka_2.11-0.10.2.0/zookeeper/3001

clientPort=3001

initLimit=5

syncLimit=2

server.1=localhost:2888:3888

server.2=localhost:2889:3889

server.3=localhost:2890:3890

### zookeeper 2번 인스턴스 설정
cp config/zookeeper.properties config/zookeeper-3002.properties


vi config/zookeeper-3002.properties

dataDir=/Users/1500136/Downloads/kafka_2.11-0.10.2.0/zookeeper/3002

clientPort=3002

initLimit=5

syncLimit=2

server.1=localhost:2888:3888

server.2=localhost:2889:3889

server.3=localhost:2890:3890


### zookeeper 3번 인스턴스 설정
cp config/zookeeper.properties config/zookeeper-3003.properties

vi config/zookeeper-3003.properties

dataDir=/Users/1500136/Downloads/kafka_2.11-0.10.2.0/zookeeper/3003

clientPort=3003

initLimit=5

syncLimit=2

server.1=localhost:2888:3888

server.2=localhost:2889:3889

server.3=localhost:2890:3890

### 인스턴스 id 파일 생성
echo 1 > zookeeper/3001/myid

echo 2 > zookeeper/3002/myid

echo 3 > zookeeper/3003/myid


### zookeeper 실행
bin/zookeeper-server-start.sh config/zookeeper-3001.properties

bin/zookeeper-server-start.sh config/zookeeper-3002.properties

bin/zookeeper-server-start.sh config/zookeeper-3003.properties


# kafka 클러스터 구축
### 설정 파일 복사
cp config/server.properties config/server-1.properties

cp config/server.properties config/server-2.properties

cp config/server.properties config/server-3.properties

### kafka 1번 인스턴스 설정
vi config/server-1.properties

broker.id=1

listeners=PLAINTEXT://:9091

log.dirs=/tmp/kafka-logs-1

zookeeper.connect=localhost:3001,localhost:3002,localhost:3003

### kafka 2번 인스턴스 설정
vi config/server-2.properties

broker.id=2

listeners=PLAINTEXT://:9092

log.dirs=/tmp/kafka-logs-2

zookeeper.connect=localhost:3001,localhost:3002,localhost:3003

### kafka 3번 인스턴스 설정
vi config/server-3.properties

broker.id=3

listeners=PLAINTEXT://:9093

log.dirs=/tmp/kafka-logs-3

zookeeper.connect=localhost:3001,localhost:3002,localhost:3003

### kafka 실행
bin/kafka-server-start.sh config/server-1.properties

bin/kafka-server-start.sh config/server-2.properties

bin/kafka-server-start.sh config/server-3.properties

# topic 생성

bin/kafka-topics.sh --create --zookeeper localhost:3001 --replication-factor 3 --partitions 4 --topic test


# topic 확인

bin/kafka-topics.sh --describe --zookeeper localhost:3002 --topic test

bin/kafka-topics.sh --describe --zookeeper localhost:3003 --topic test

bin/zkCli.sh -server localhost:3002


# Producer/Consumer
bin/kafka-console-producer.sh --broker-list localhost:9091 --topic test

bin/kafka-console-consumer.sh --bootstrap-server localhost:9093 --from-beginning --topic test

# Fault-Tolerance(장애허용시스템)
bin/kafka-topics.sh --describe --zookeeper localhost:3001 --topic test

ps aux | grep server-1.properties

kill -9 pid

bin/kafka-topics.sh --describe --zookeeper localhost:3001 --topic test


* http://epicdevs.com/17
* http://kafka.apache.org/quickstart