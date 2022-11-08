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

```shell
sudo docker run -p {포트번호}:{포트번호} {도커 이미지명}:{태그명}
```

### 3. GenieLabs 도커 레지스트리에 이미지 push

```shell
sudo docker login HARBOR_ADDRESS
# sudo docker commit CONTAINER SOURCE_IMAGE:TAG
sudo docker tag SOURCE_IMAGE:TAG HARBOR_ADDRESS/PROJECT_NAME/IMAGE:TAG
sudo docker push HARBOR_ADDRESS/PROJECT_NAME/IMAGE:TAG
```

* `Harbor` 정보 담당자에게 문의 (✉ hayeong.jeon@kt.com)
* 이미지 push 후 도커 이미지명/태그명/API 사용 포트 담당자에게 공유
* 폴더 마운트 필요 시, 필요한 용량 및 디렉토리 위치를 함께 전달
* 기타 옵션 필요 시, 별도 협의
