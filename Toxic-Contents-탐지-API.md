## Overview
사용자가 전달한 텍스트의 문장 내에 유해표현(Toxic Contents)이 포함되어 있는지 여부를 판별한다.

## 기술 설명
언어모델의 학습/평가, 문장생성 등의 기반 서비스 단계에서 입/출력 문장에서 유해표현을 탐지하여 대응하기 위해 활용이 가능합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/toxic-classifier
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
    |  `id`  | String (선택)| 이 request의 구분자, 값이 있는 경우 응답에 동일한 id를 리턴 |
    |  `user_id`  | String (**필수**)| API 호출하는 user 구분 정보 ("NIPA") |
    |  `data`  | JSON Array (**필수**)| 감정 분석할 텍스트 데이터 (1~500자) |
    |  `top_n` | Number (선택)    | 감정 표현부 추출 개수 (0~5, default:0) |


## Response
- Status Code
    |   Code   |     Description      |
    | -------- | -------------------- |
    |  `200`  | 요청 성공 |
    |  `400`  | parameters 설정 오류 |
    |  `401`  | 권한 없음 |
    |  `500`  | 시스템 에러 |

- Response Body (`JSON` 객체)
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `emotion`  | String | 감정 분석 결과: anger, neutral |
    |  `confidences` | JSON | anger과 neutral에 대한 점수를 float 값으로 제공 |
    |  `expressions`* | JSON | 감정 표현부의 문장 내 위치 정보: 단어 시작 인덱스 (start_offset), 단어 길이 (length) |

    *Request의 `top_n`이 0 이면 전달하지 않음

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client-key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"text" : "아까부터 화가 나서 미치겠는데, 어떻게 하지?", "top_n" : 3 }' https://aiapi.genielabs.ai/kt/nlp/emotion-analysis
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/emotion-analysis"
   headers = {
        "x-client-key":"{apiKey}",
        "x-client-signature":"{signature}",
        "x-auth-timestamp": "{timestamp}"],
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text": "아까부터 화가 나서 미치겠는데, 어떻게 하지?", "top_n": 3}) 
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
  "code":"200",
  "message":"Success",
  "text": "아까부터 화가 나서 미치겠는데, 어떻게 하지?",
  "result": {
    "emotion": "anger", 
    "confidences": { "anger": 1.4227, "neutral": -1.9582 },
    "expressions": [
      { "start_offset":6, "length":2 },
      { "start_offset":9, "length":2 },
      { "start_offset":11, "length":5 }
    ]
  }
}
```

***
