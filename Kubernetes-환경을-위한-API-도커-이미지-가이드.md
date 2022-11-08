1. Kubernetes 상에서 API 도커 컨테이너가 실행되도록 이미지를 재빌드합니다.

    ex. fastapi + uvicorn 조합의 80 포트를 사용하는 API Dockerfile 예시
    ```
    FROM 이미지명:태그명
    
    WOKRDIR /app/
    
    COPY ./test.py /app/
    
    CMD ["uvicorn", "test:app", "--host", "0.0.0.0", "--port", "80"]
    ```

2. 재 빌드된 이미지로 아래 명령어 시 컨테이너가 정상적으로 구동되는지 테스트 합니다.
    ```
    sudo docker run -p {포트번호}:{포트번호} {도커 이미지명}:{태그명}
    ```

3. Harbor에 도커 이미지 push 후, 도커 이미지명/태그명/API 사용 포트 번호를 담당자에게 전달합니다.
    * 폴더 마운트 필요 시, 필요한 용량 및 디렉토리 위치를 함께 전달
    * 기타 옵션 필요 시, 별도 협의
