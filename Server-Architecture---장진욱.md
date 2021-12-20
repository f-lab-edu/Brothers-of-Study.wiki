### 1차 배포 아키텍처.

- Github 에서 푸시하면 바로 서버에 반영되도록 작업. (따로 프로젝트 생성해서 작업했음.) 
  - 1. Github 푸시하면 Jenkins 서버로 Webhook이 날아감.
  - 2. 젠킨스 서버에서는 main 브랜치에 있는 Jenkinsfile을 실행.
  - 3. CI 과정을 거쳐 생성된 jar 파일을 SSH 프로토콜을 통해 WAS가 있는 서버로 전송 및 WAS에 존재하는 deploy.sh 실행
  - 4. deploy.sh를 통해 실행중인 서버를 종료하고, 새로 받아온 jar파일을 실행.

- 도커는 사용하지 않았음.
  - 학습을 목적으로한 프로젝트이기때문에 도커를 사용하지 않는 것이 더 도움될거라고 판단.
  - 이전 프로젝트에서 도커를 사용한 배포 경험있음. -> 사용하지 않는 방법으로 해보고 싶었음.

총 4대의 서버 사용. 모두 Compact 1vCPU 2G 사용. 가장 낮은 스펙. 이후 성능테스트를 거치면서 서버 스케일업 예정.
- WAS
- Jenkins
- Redis
- MySQL

![스크린샷 2021-12-21 오전 5 10 49](https://user-images.githubusercontent.com/74256905/146826728-4769cedc-1aa9-4517-8f60-018236fecbdc.png)

---


### 2차 배포 아키텍처.

- Nginx 도입
- 무중단, 다중화 구성
- Redis 캐시 서버 추가.
- MySQL Replication

![스크린샷 2021-12-21 오전 5 11 02](https://user-images.githubusercontent.com/74256905/146826751-04df6907-31dc-464f-a6a3-261588ee9670.png)

#### 추가로 고려해볼 사항

- Firebase 푸시 알람
- 채팅 서버