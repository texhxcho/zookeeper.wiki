# Zookeeper 는?
분산 코디네이터
분산 클러스터에서는 수집대~수천대 머신들이 동작하는데 이에 대한 설정 및 접속, Fail 등을 하나하나 관리할 수 없다
어떤 특정 데이터를 동기화 하거나 Fail 했는지 담당하는 모듈이라 보면 되겠다
 
# Data Model
Znode 라고 불리우며 디렉토리 구조로 데이터를 저장한다.

# 설치 및 실행
다운로드 : http://www.apache.org/dyn/closer.cgi/zookeeper/

서버실행 : bin/zkServer.sh start

CLI 실행 : bin/zkCli.sh -server 127.0.0.1:2181

# 기본 사용법
ls /
 
노드 생성 : create /test_node1 node1

                create /test_node2 node2

                create /test_node1/child_node1 child1
 
노드 정보 : get /test_node1

data : 노드의 데이터를 확인 할 수 있다.

cZxid : 노드의 생성 id

mZxid : 노드의 수정 id

mtime : 노드가 수정된 시간

ctime : 노드가 만들어진 시간

dataLength : 노드 데이터의 크기

dataVersion : 노드 데이터에 대한 버전이다. 데이터가 변경되면 1씩 올라간다.

numChildren : 노드가 가지고 있는 하위 디렉토리의 갯수

노드 삭제 : delet /test_node2
 
데이터 변경 : set /test_node1/child_node1 child1_modify

                    get /test_node1/child_node1
 
# Watch
Watch 를 걸고 : ls /test_node1 watch

다른 Cli 실행 : bin/zkCli.sh -server 127.0.0.1:2181

                     delete /test_node1/child_node1
 
 
참조 : http://bcho.tistory.com/1016