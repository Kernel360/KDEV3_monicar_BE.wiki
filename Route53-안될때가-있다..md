## Title : Route53가 제대로 동작하지 않을 때가 있다.

현재 프로젝트의 아키텍처는 아래와 같다.
![image](https://github.com/user-attachments/assets/e66b66ed-dd89-40f1-8153-db258ff65883)

[카프카1]

![image](https://github.com/user-attachments/assets/90792b3b-ec05-4281-b027-fd84fd10b407)

[카프카2]

![image](https://github.com/user-attachments/assets/e078d770-5a3d-427c-9c6b-b902475f7988)

[카프카3]

![image](https://github.com/user-attachments/assets/49fa8d08-a04d-4bc0-9972-1aa4133d1286)

### 직면한 문제 : [카프카3]에서 기존 토픽을 상세조회하려고 하는데 위와 같이 timeout이 떴다.

### 위 문제 해결을 위해 시도한 방법

**1. 위 에러와 동일한 블로그를 찾았다.**
https://wildeveloperetrain.tistory.com/219 블로그를 통해 카프카의 [server.properties](http://server.properties) 정보에서 listeners 정보를 업데이트 해주었다.

![image](https://github.com/user-attachments/assets/de29403a-7e29-4c58-9cd4-5ca08c58a4f0)
→ 그래도 안됨.

**2. 주키퍼가 내가 설정한 토픽을 잘 바라보고 있는지 의심이 들었다.**

https://developnote-blog.tistory.com/172 블로그대로
`./zookeeper-shell.sh 172.31.8.236:2181` 를 통해 직접 주키퍼에 접근했다.

![image](https://github.com/user-attachments/assets/c5838e81-3bb6-4eb1-aea2-209da8a4b2c6)
주키퍼가 내가 만든 토픽들을 제대로 보고 있었다.
→ 결론적으로 이 부분이 아니었음.

**3. 각 서버간의 주키퍼와 카프카가 잘 켜져있는지 확인하기 위해, 9092, 2181 포트가 켜져있는지 확인했다.**

아래와 같이 모두 잘 켜져있었음. → 결론적으로 이 부분이 아니었음.

[카프카1] 
![image](https://github.com/user-attachments/assets/02bbd9de-fd1b-4458-bd43-df85fd9a0617)

[카프카2]
![image](https://github.com/user-attachments/assets/59cf3052-593c-4fe9-9111-32005705a9c5)

[카프카3]
![image](https://github.com/user-attachments/assets/bf9d7cfe-98fc-4299-b0f7-1155fe709362)

**4. 토픽을 상세조회할때, 카프카를 통해 토픽 상세조회, 주키퍼를 통해 토픽 상세조회를 했다.**
**카프카를 통해 토픽을 상세조회할때, timeout이 났다. (주키퍼를 통해 토픽 상세조회 시 올바르게 동작) → 왜?**

`~/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --topic cycleInfo-json-topic --describe`
![image](https://github.com/user-attachments/assets/e5093c5c-9a5d-4b8c-91bf-008ec0d4dd97)

`~/kafka/bin/kafka-topics.sh --zookeeper 172.31.11.207:2181, 172.31.3.191:2181, 172.31.8.236:2181 --topic cycleInfo-json-topic --describe`
![image](https://github.com/user-attachments/assets/a2f8d481-5635-4875-a9eb-0c86c3b5b824)

껐다 켜보자.
근데 termius에서 해당 EC2로 접속이 안되더라.
설마 route53이 문제인가?

[dig 도메인명 명령어]를 통해 내 자신, 상대방의 카프카 등의 도메인에 맞는 ip인지 확인했다.
!! 카프카3이 도메인에 맞는 ip가 아니었다.
**기존에 route53에 ec2의 public ip을 넣어주었음에도 불구하고 제대로 동작을 안했던 것이다.**

![image](https://github.com/user-attachments/assets/4d92d895-2fe5-4197-8b6d-737f8cab55ce)
처음으로 돌아가자. 난 애초에 토픽을 상세조회하려고하는데 time out이 났고 이로 인해 제대로 동작이 안되었다.
토픽을 상세조회할때 사용한 명령어가 어떤식으로 동작하는지 확인하기 위해, `cat kafka-topics.sh`를 입력했다.
[kafka-topics.sh](http://kafka-topics.sh)는 아래처럼 kafka.admin.topiccommand "$@” 로 되어있었다.

![image](https://github.com/user-attachments/assets/35eccc81-f4c3-44b0-8543-08211434d411)

[내부 코드](https://github.com/a0x8o/kafka/blob/master/core/src/main/scala/kafka/admin/TopicCommand.scala#L299)를 확인하니, 살아있는 노드들을 확인할때 (liveBrokers) 도메인에 맞는 ip로 접근해야하는데 도메인에 맞지 않는 ip로 접근하다보니, timeout이 발생했던 것이다.

![image](https://github.com/user-attachments/assets/8a8830d3-3767-4aa9-aa6d-91734b7c67f1)

궁극적으로 route53가 올바르게 동작하지 않아, 제대로 DNS질의를 하지 못한것이었고, 난 /etc/hosts 파일에 도메인에 맞는 ip를 명시적으로 넣어줌으로써 해결할 수 있었다.
