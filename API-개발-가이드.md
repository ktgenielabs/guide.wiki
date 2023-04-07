## GenieLabs API 개발 가이드
💻 아래 유의사항을 참고하여 GenieLabs API 개발 및 규격서를 준비합니다.

* URL Rules: [GenieLabs REST API Endpoint Naming Convention](https://github.com/ktgenielabs/guide/wiki/AI-API-%EB%93%B1%EB%A1%9D-%EB%B0%A9%EB%B2%95#%EC%B0%B8%EA%B3%A0-genielabs-rest-api-endpoint-naming-convention) 

* G/W의 연동을 위해 `http Restful` 형태로 처리
  * 지원 예시: URL/URI에 식별 값(id 등) 활용 가능
  * 미지원 예시: http GET 전송 방식으로 데이터를 담아 POST로 전송 불가 (ex. `http://localhost/example?user=id&arrList=%EB%AF...`)
  * 연동 요청형식은 `Content-Type application/json` 권장
  * TCP 소켓을 활용한 별도 처리 필요 시 협의 필요

* `Request`/`Response` 파라미터 규격 Tips
  * mandatory, optional 구분 필수
  * 내용에 맞는 자료형 사용 (ex. 문자열은 `String`, 숫자는 `Number` Type 사용)
    * 문자열 인코딩은 `UTF-8` 사용
  * 성공, 실패, 예외 등 다양한 케이스에 대한 응답코드 정상 동작하는지 확인
  * **G/W와 연동검토(혹은 연동개발) 중 응답결과 및 JSON 응답 파라미터 임의 수정 지양**

* 엔진 상태 코드 및 메시지 Response에 추가
    | Name | Type | Description|
    |------|------|------------|
    |`code`| `Int`  | 에러인 경우 HTTP 상태 코드와 구분을 위해 음수 값으로 전달|
    |`message`|`String`|에러인 경우 에러 내용 전달|

    | Status Code | Code | Description |
    |-------------|------|-------------|
    |400          | 5000 | HTTP_INVALID_METHOD - HTTP Request Method(GET, POST) 오류 |
    |             | 5001 | HTTP_REQ_BODY_PARAM_ERR - 요청 파라미터 설정 오류 |
    |             | 5002 | Request Body 포맷 오류 - MULTIPART_PARSE_ERR   -   MULTIPART_READ_ERR   -   JSON_UNMARSHAL_ERR |
    |401          | 5003 | AUTH_ERR - 인증 실패 |
    |429          | 5004 | AIAPIUSAGE_DAILY_LIMIT_EXCEED - 일 호출 건 수 초과 |
    |500          | 5005 | REQ_BODY_READ_ERR - Request Body data read 에러 |
    |             | 5006 | HTTP_REQ_CREATE_ERR - http.Request() 에러 |
    |             | 5007 | HTTP_SEND_REQ_ERR - 엔진 연동 에러(타임아웃 등) |
    |             | 5008 | RESP_BODY_READ_ERR - Response Body data read 에러|
    |             | ... | 등등 |



</div>

<!--EndFragment-->
</body>

</html>


* API 미터링 정보 Response에 추가
  * NLP API
    | Name | Type | Description|
    |------|------|------------|
    |`total_token_count`|`Int`(선택)|미터링을 위해 사용할 token count 값을 전달|
    * 예) 입/출력 데이터 토큰 개수의 합