GenieLabs Kubernetes에 API 구축을 원하시는 경우, 아래 가이드를 참고해주세요.


### 1. Kubernetes 상에서 API 컨테이너가 실행되도록 이미지 재빌드
ex. 80 포트를 사용하는 API `Dockerfile` 예시
```shell
FROM 이미지명:태그명
WOKRDIR /home/workdir
EXPOSE 80
CMD "python", "-m", "api"
```

### 2. 재 빌드된 이미지로 컨테이너가 정상 구동되는지 테스트
* `priviledged`, unsafe `sysctl` 옵션 지양
  * [Kubernetes sysctl](https://kubernetes.io/ko/docs/tasks/administer-cluster/sysctl-cluster/) 참고

### 3. 담당자에게 API 설치를 위한 정보 전달 
* Harbor push할 서버 공인IP 정보
* 도커 컨테이너 실행시 필요한 옵션 (docker run 명령어)
* 도커 컨테이너 정상동작 확인 방법 (명령어, 스크립트 등)
* 도커 컨테이너 호출 path (이미지명/태그명/사용 포트)
* 폴더 마운트 필요 시, 필요한 용량 및 디렉토리 위치를 함께 전달
  * PV에 마운트할 데이터가 있는 경우, 직접 접근제어 시스템을 통해서 데이터 업로드 필요
  * 접근제어 시스템 접속을 위한 정보 전달
    * 접근제어시스템 계정(사번)
    * 이름, 핸드폰, 소속기관/담당명, 이메일 주소
    * 서버 내부/외부 IP 전달
* 기타 옵션 필요 시, 별도 협의


### 4. GenieLabs 도커 레지스트리에 이미지 push

```shell
sudo docker login HARBOR_ADDRESS
# sudo docker commit CONTAINER SOURCE_IMAGE:TAG
sudo docker tag SOURCE_IMAGE:TAG HARBOR_ADDRESS/PROJECT_NAME/IMAGE:TAG
sudo docker push HARBOR_ADDRESS/PROJECT_NAME/IMAGE:TAG
```