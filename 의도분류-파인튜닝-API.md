## Overview
대규모 언어 데이터 신경망에 기반하여 파악하고자 하는 의도 문장을 학습시키고 분류하는 기술입니다.

## 기술 설명
의도 분류(Intent Classification)는 텍스트에 담긴 목적이나 상황 등을 매핑 및 분류하는 기술입니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

API 사용을 위해서 학습(파인튜닝)된 모델이 필요합니다. 파인튜닝은 MI:DEUM LETS 를 통해서 진행합니다.

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/intent-classification
- Method: `POST`
- Request Header
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `Content-Type`  | String (**필수**)| `"application/json"` |
    |  `x-client-key` | String (**필수**)    | Genielabs에서 발급받은 client-key |
    |  `x-client-timestamp` | String (**필수**)    | Timestamp 값 (`yyyyMMDD24hhmmssSSS`) |
    |  `x-client-signature` | String (**필수**)    | Signature 값 (genielabs에서 발급받은 client-id와 client-secret으로 생성)<br>([참고.AI API 사용방법](https://github.com/ktgenielabs/guide/wiki/AI-API-사용-방법)) |

- Request Body (`JSON` 객체)

    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `serviceInstanceId`  | String (**필수**)| LETS를 통해 배된 서비스 ID (Max Length: 50, ex: "jfyduuw")|
    |  `utterance`  | String (**필수**)| 의도분류에 사용할 입력 문장(Max Length: 500) |

## Response
- Status Code
    |   Code   |     Description      |
    | -------- | -------------------- |
    |  `200`  | 요청 성공 |
    |  `400`  | parameters 설정 오류 |
    |  `401`  | 권한 없음 |
    |  `500`  | 시스템 에러 |

- Response Body
    <table>
    <tr>
      <td colspan="2"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="2"><code>resultCode</code></td>
      <td>String</td>
      <td>결과코드: "0000"(정상)</td>
    </tr>
    <tr>
      <td colspan="2"><code>result</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td colspan="2"><code>input_token_count</code></td>
      <td>Number</td>
      <td>입력 문장의 토큰 개수</td>
    </tr>
    <tr>
      <td colspan="2"><code>total_token_count</code></td>
      <td>String</td>
      <td>총 토큰 개수, 여기서는 입력 문장의 토큰 개수와 동일</td>
    </tr>
    <tr>
      <td colspan="2"><code>data</code></td>
      <td>JSON List</td>
      <td>다음으로 구성된 객체 리스트</td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>result</code></td>
      <td>String</td>
      <td>의도명</td>
    </tr>
    <tr>
      <td><code>confidence</code></td>
      <td>String</td>
      <td>결과에 대한 신뢰도</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client-key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"serviceInstanceId" : "4h9of2ff3", "utterance":"배송 온 물건에 흠집이 있는데 교환 되나요?" }' https://aiapi.genielabs.ai/kt/nlp/intent-classification
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/intent-classification"
   headers = {
        "x-client-key":"{client-key}",
        "x-client-signature":"{signature}",
        "x-auth-timestamp": "{timestamp}"],
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"serviceInstanceId" : "4h9of2ff3", "utterance":"배송 온 물건에 흠집이 있는데 교환 되나요?"}) 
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
  "resultCode": "0000", 
  "result": "Execute Service Instance Success!", 
  "input_token_count": 18, 
  "total_token_count": 18, 
  "data": [
    {"result": "교환문의", "confidence": 0.9990325},
    {"result": "AS문의", "confidence": 0.00026846},
    {"result": "불편사항접수", "confidence": 0.0008308}
    ]
}
```

***
