# 배포 아키텍처.

현재 MySQL Replication을 제외하고 구현 완료.

> 목표: Github 에 푸쉬하면 바로 분산 서버에 무중단 배포.

### 동작 시나리오.
1. Github에 푸시. -> Jenkins서버로 Webhook 전송.
2. Jenkins 서버에서 테스트 및 빌드
3. Nginx 서버로 jar 파일 전송 및 Nginx 서버에 있는 스크립트를 실행.

> 무중단 배포 아키텍처는 블루-그린 배포를 사용.
>
> 각 WAS 서버에서는 8081, 8082 포트로 서버가 실행되고 있음.
>
> 서버셋은 profile로 구분 (8081 - profile1, 8082 - profile2)

스크립트는 다음과 같이 동작합니다.

4. 현재 동작하고 있는 서버의 profile 확인 -> 사용할 profile 설정 (/profile 엔드포인트) 
5. Nginx 서버에서 WAS 서버로 다시 jar 파일 전송 및 원격으로 스크립트 실행.
6. 원격 서버에서는 사용할 profile에서 실행중인 프로세스있는지 확인 후 있다면 종료.
7. 받아온 jar 파일 실행 및 해당 서버가 잘 동작하나 테스트.(/health 엔드포인트)
8. 생성한 서버가 정상 동작한다면 -> nginx 설정에서 새로 동작하는 profile 서버셋을 바라보게 설정.
9. nginx reload

> 로드밸런싱은 라운드 로빈 알고리즘을 적용.

총 6대의 서버 인스턴스를 사용. 모두 Compact 1vCPU 2G 사용. 가장 낮은 스펙. 이후 성능테스트를 거치면서 Scale-Up, Scale-Out 예정.
- WAS1 
- WAS2
- Nginx
- Jenkins
- Redis-Cache, Redis-Session
- MySQL

![스크린샷 2021-12-21 오전 5 11 02](https://user-images.githubusercontent.com/74256905/146826751-04df6907-31dc-464f-a6a3-261588ee9670.png)
