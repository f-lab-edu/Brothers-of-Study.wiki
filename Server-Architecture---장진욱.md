# 배포 아키텍처.

> 목표: Github 에 푸쉬하면 바로 분산 서버에 무중단 배포.
>
> 무중단 배포 아키텍처는 블루-그린 배포를 적용.
>
> 로드밸런싱은 라운드 로빈 알고리즘을 적용.

총 6대의 서버 인스턴스를 사용.
- WAS1 
- WAS2
- Nginx
- Jenkins
- Redis-Cache, Redis-Session
- MySQL-Master, MySQL-Slave

### 동작 시나리오.
- Github로 푸시. -> Jenkins서버로 Webhook 전송.
- Jenkins 서버에서 CI(테스트 및 빌드)
- 빌드한 Jar 파일 및 배포 스크립트 실행.
- 배포 스크립트를 통해 분산 서버에 무중단 배포 적용.

![스크린샷 2021-12-21 오전 5 11 02](https://user-images.githubusercontent.com/74256905/146826751-04df6907-31dc-464f-a6a3-261588ee9670.png)
