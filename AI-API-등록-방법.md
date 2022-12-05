[GenieLabs](https://genielabs.ai) 사용자라면 누구나 AI API Provider가 될 수 있습니다.

배포 프로세스는 아래를 참고해주세요. (문의: genielabs@kt.com)
> API 개발 -> API 등록 -> API 엔진 구축 및 G/W 연동 -> API 명세 작성 -> API 배포

<table>
  <tr>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%93%B1%EB%A1%9D%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4_%EC%83%81%EC%84%B81.png" width="1000"/>
    </td>
  </tr>
</table>

## 0️⃣. (사전 준비) API 개발
💻 아래 유의사항을 참고하여 GenieLabs용 API 개발 및 규격서를 준비합니다.

* URL Rules: [GenieLabs REST API Endpoint Naming Convention](#%EC%B0%B8%EA%B3%A0-genielabs-rest-api-endpoint-naming-convention) 
* G/W의 연동을 위해 `http Restful` 형태로 처리
  * 지원 예시: URL/URI에 식별 값(id 등) 활용 가능
  * 미지원 예시: http GET 전송 방식으로 데이터를 담아 POST로 전송 불가 (ex. `http://localhost/example?user=id&arrList=%EB%AF...`)
  * 연동 요청형식은 `Content-Type application/json` 권장
  * TCP 소켓을 활용한 별도 처리 필요 시 협의 필요
* `Request`/`Response` 파라미터 규격 Tips
  * mandatory, optional 구분 필수
  * 내용에 맞는 자료형 사용 (ex. 문자열은 `String`, 숫자는 `Number` Type 사용)
  * JSON 응답의 `Key` 명칭(Text, text, textArea, TextMessage, inputValue 등), `Value` 데이터 타입(String, Number 등) 변경 지양
  * 문자열 인코딩은 `UTF-8` 사용
  * Response 결과 코드
    | Name | Type | Description|
    |------|------|------------|
    |`code`| Int  | 에러인 경우 HTTP 상태 코드와 구분을 위해 음수 값으로 전달|
    |`message`|String|에러인 경우 에러 내용 전달|
    |`total_token_count`|Int|token count가 필요한 경우, 미터링을 위해 사용할 최종 값을 전달|

    * 성공, 실패, 예외 등 다양한 케이스에 대한 응답코드 정상 동작하는지 확인
    * **G/W와 연동검토(혹은 연동개발) 중 응답결과 임의 수정 지양**

## 1️⃣. API 등록

1. [GenieLabs](genielabs.ai/accout/login) 회원가입 및 로그인 후 API 등록 버튼을 클릭합니다.
    > [Developer Console > API Provider > API 등록](https://genielabs.ai/console/provider/status)

<table>
  <tr>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%93%B1%EB%A1%9D.png" width="1000"/>
    </td>
  </tr>
</table>

2. API 등록 신청 페이지를 작성 후 등록 신청합니다. 
    * 이용 범위와 상관 없이 API 리스트는 AI Eco Space에 노출되며, 범위에 따라 상세조회, API 사용 신청 권한이 설정됨
    * `API 요약`에는 AI Eco Space 카드에 노출 될 한 문장 작성 (ex. ~기능, ~기술, ~제공 과 같은 형식으로 작성)
    * `API 소개`에는 서비스 개요, 특징, 활용 사례 등을 구체적으로 서술
    * API Serving 환경이 별도로 구축되어 있는 경우, `Dedi`로 표기 후 기타 요청사항에 연동 필요한 API 서버 정보 기입
    * API Serving 환경 구축이 필요한 경우, `Dedi` 또는 `Kubernetes` 환경 신청
      * `Kubernetes` 배포 권장
        👉 [Kubernetes 배포 가이드](https://github.com/ktgenielabs/guide/wiki/Kubernetes-%ED%99%98%EA%B2%BD%EC%9D%84-%EC%9C%84%ED%95%9C-API-%EB%8F%84%EC%BB%A4-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EA%B0%80%EC%9D%B4%EB%93%9C)
    * 회사 로고는 KT가 아닌 경우만 등록
3. 관리자가 검토 후 API 구축을 위해 다음 단계를 안내드립니다.

## 2️⃣. API 엔진 구축 및 G/W 연동
1. GenieLabs `Kubernetes` 또는 `Dedi` 서버에 API 구축이 완료되면, 아래 정보를 관리자에게 제출합니다.
    - API 엔진을 호출할 Endpoint 서버 IP, 포트 또는 URL
      - | API Name | Dedi/K8S | IP(URL) | Port | Path | curl 명령어 | 샘플 데이터 | 비고 |
        |----------|----------|---------|------|------|-------------|------------|-----|
        | | Serving 방식 택1 | | | | | | |

    - API 자체 테스트 결과 전달
      - 성공, 실패, 예외 등 다양한 케이스에 대한 테스트 진행 결과 전달 (응답코드, 메시지 포함)

2. G/W 연동이 완료되면 최종 호출 테스트를 진행합니다.
3. 호출 테스트까지 완료되면, API 명세 작성 단계를 진행합니다.

## 3️⃣. API 명세 작성
1. 구축이 완료된 API에 대해 상세 명세를 작성합니다.
    > [Developer Console > API Provider > API 등록현황](https://genielabs.ai/console/provider/status)

<table>
  <tr>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%AA%85%EC%84%B8.PNG" width="1000"/>
    </td>
  </tr>
</table>


<table>
  <tr>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%AA%85%EC%84%B81.png" width="500"/></p>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%AA%85%EC%84%B82.png" width="500"/></p>
    </td>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%AA%85%EC%84%B83.png" width="500"/></p>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/API%EB%AA%85%EC%84%B84.png" width="500"/></p>
    </td>
  </tr>
</table>

- API 식별자: 아래 API 식별자 표기법을 참고. **식별자가 잘못 작성될 경우 API 사용 불가능.**
- API 사용방법(Tutorial)
  - API 사용 방법을 단계별로 상세하게 설명
  - **예시 샘플 코드 작성**
- API 상세
  - Request Header는 [API 인증 방법](https://github.com/ktgenielabs/guide/wiki/AI-API-%EC%82%AC%EC%9A%A9-%EB%B0%A9%EB%B2%95)에 따른 기본 고정 값 사용
  - 각 파라미터에 대한 자세한 설명 및 필수여부, 자료형, 디폴트값 작성
      - json 객체의 경우 `Object` Type을 선택
  - 해당 값 기반으로 Free Trial에서 API 호출이 이루어지며, 이 때 디폴트값으로 작성된 값을 호출 시 사용함
- API 외부 URL로 이동: 외부 URL의 소개글만 제공하고자 하는 경우 (해당 링크로 바로 이동)


2. 명세 등록 시, 관리자가 확인 후 승인 또는 반려합니다.

## 4️⃣. API 배포 완료

<table>
  <tr>
    <td>
      <p align="center"><img src="https://github.com/ktgenielabs/guide/blob/main/images/%EB%B0%B0%ED%8F%AC%EC%99%84%EB%A3%8C.png" width="1000"/>
    </td>
  </tr>
</table>

명세 작성이 승인된 API는 `API 배포` 로 표시되며, [AI Eco Space](https://genielabs.ai/ecospace/api)에 해당 API가 노출됩니다.

이후 Developer Console > API Provider > API 등록현황에서 자유롭게 명세서 수정이 가능합니다.



## (참고) GenieLabs REST API Endpoint Naming Convention

### 📃 규칙

1. API을 호출하기 위한 `url`의 path와 GenieLabs에서 사용하는 `API 식별자`는 “회사명”, “카테고리”, “api이름” 등의 3가지 값으로 구성
    > 2-depth 이상의 카테고리가 필요할 경우, ‘-’를 이용하여 표현. ex: vision 내 digital-health → _vision-digital-health_
2. “회사명”, “카테고리”, “api이름” 각각은 50글자를 넘을 수 없음
3. “회사명”, “카테고리”, “api이름” 각각은 소문자, 숫자, ‘-’ 만 사용하여 표기
4. `API 식별자`는 `{회사명}_{카테고리}_{api이름}` 으로 구성
5. `url`의 path는 `{회사명}/{카테고리}/{api이름}` 으로 구성
6. KT API인 경우, 아래 카테고리 중 하나를 선택
    > `voice`, `nlp`, `vision`, `industry`, `network`, `miscellaneous`
7. 그 외 API인 경우, 임의로 정의 가능하나 아래 카테고리 중 선택하는 것을 권장함
* `kt` voice, nlp, vision, industry, network
* `paper with code` medical, methodology, time series, graphs, playing games, audio, computer code, adversarial, reasoning, music, miscellaneous
* `rapid api` data, sports, finance, travel, entertainment, location, science, food, transportation, business, tools, text analysis, weather, gaming, sms, events, health and fitness, payments, financial, translation, storage, logistics, database, search, reward, mapping, machine learning, email, news, media, video, images, ecommerce, devices, business software, advertising, education, media, social, commerce, communication, monitoring, energy, movies, other

### 📌 예시
1. `url`: _kt/vision/face-detection-and-recognition_ → `API 식별자`: _kt_vision_face-detection-and-recognition_
2. `url`: _kt/voice/genie-voice_ → `API 식별자`: _kt_voice_genie-voice_
3. `url`: _kt/vision-digital-health/thyroid-cancer-diagnosis-assistant_ → `API 식별자`: _kt_vision-digital-health_thyroid-cancer-diagnosis-assistant_
