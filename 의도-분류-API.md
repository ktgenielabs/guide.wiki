## Overview
대규모 언어 데이터 신경망에 기반하여 파악하고자 하는 의도 문장을 학습시키고 분류하는 기술입니다.

## 기술 설명
의도 분류(Intent Classification)는 텍스트에 담긴 목적이나 상황 등을 매핑 및 분류하는 기술입니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

API 사용을 위해서 학습(파인튜닝)된 모델이 필요합니다. [의도분류학습(파인튜닝) 가이드](https://github.com/ktgenielabs/guide/wiki/%EC%9D%98%EB%8F%84-%EB%B6%84%EB%A5%98-%ED%95%99%EC%8A%B5(%ED%8C%8C%EC%9D%B8%ED%8A%9C%EB%8B%9D-)%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하세요.

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/aicc-shinhan-nlp
- Method: `POST`
- Request Header
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `Content-Type`  | String (**필수**)| `"application/json"` |
    |  `x-client-key` | String (**필수**)    | Genielabs에서 발급받은 client-key |
    |  `x-auth-timestamp` | String (**필수**)    | Timestamp 값 (`yyyyMMDD24hhmmssSSS`) |
    |  `x-client-signature` | String (**필수**)    | Signature 값 (genielabs에서 발급받은 client-id와 client-secret으로 생성)<br>(참고. [AI API 사용방법](https://github.com/ktgenielabs/guide/wiki/AI-API-사용-방법)) |

- Request Body (`JSON` 객체)

    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `workspaceId`  | String (**필수**)| 생성한 workspace ID<br>(참고. [의도분류학습(파인튜닝) 가이드](https://github.com/ktgenielabs/guide/wiki/%EC%9D%98%EB%8F%84-%EB%B6%84%EB%A5%98-%ED%95%99%EC%8A%B5(%ED%8C%8C%EC%9D%B8%ED%8A%9C%EB%8B%9D-)%EA%B0%80%EC%9D%B4%EB%93%9C)) |
    |  `message` | String (**필수**)    | 입력 문장 |
    |  `intentLimit` | Number (**필수**)    | 의도분류 개수 (default: 3) |


## Response
- Status Code
    |   Code   |     Description      |
    | -------- | -------------------- |
    |  `200`  | 요청 성공 |
    |  `400`  | parameters 설정 오류 |
    |  `401`  | 권한 없음 |
    |  `500`  | 시스템 에러 |

- Response Body (`JSON` Array)
    <table>
    <tr>
      <td colspan="2"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="2"><code>resultCode</code></td>
      <td>String</td>
      <td>결과: 200(정상), 기타(오류)</td>
    </tr>
    <tr>
      <td colspan="2"><code>resultMsg</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td colspan="2"><code>message</code></td>
      <td>String</td>
      <td>입력 문장</td>
    </tr>
    <tr>
      <td colspan="2"><code>intents</code></td>
      <td>JSON Array</td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>name</code></td>
      <td>String</td>
      <td>의도명</td>
    </tr>
    <tr>
      <td><code>score</code></td>
      <td>float</td>
      <td>의도명 별 추론된 점수 값</td>
    </tr>
    <tr>
      <td><code>rank</code></td>
      <td>JSON</td>
      <td>순위</td>
    </tr>
    </table>


## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client-key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"workspaceId" : "WORKSPACE_ID", "message" : "보험료 입금 계좌 알려줘" }' https://aiapi.genielabs.ai/kt/nlp/aicc-shinhan-nlp
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/aicc-shinhan-nlp"
   headers = {
        "x-client-key":"{apiKey}",
        "x-client-signature":"{signature}",
        "x-auth-timestamp": "{timestamp}"],
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"workspaceId" : "WORKSPACE_ID", "message" : "보험료 입금 계좌 알려줘"}) 
   response = requests.post(url, data=body, headers=headers, verify=False)
   if response.status_code == 200:
       try:
           print(response.json())
       except json.decoder.JSONDecodeError:
           print(f'json.decoder.JSONDecodeError occured.\nresponse.text: "{response.text}"')
   else:
       print(f"response.status_code: {response.status_code}\nresponse.text: {response.text}")
   ```

### Response
``` json
{
  "resultCode": "200", 
  "resultMsg": "OK", 
  "message": "보험료 입금 계좌 알려줘", 
  "intents": [
    {"resultCode": "200", "resultMsg": "OK", "name": "IB_상담사연결_보험계약대출상담보험조회기타_입금사항안내", "score": 0.5810589, "rank": 1}, 
    {"resultCode": "200", "resultMsg": "OK", "name": "IB_납입_보험료_보험료납입", "score": 0.2535409, "rank": 2}, 
    {"resultCode": "200", "resultMsg": "OK", "name": "IB_상담사연결_보험료납입및정보변경_보험료납입", "score": 0.103726014, "rank": 3}
  ]
}
```

***
