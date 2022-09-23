## Overview
키즈/반말체 기술은 입력 문장을 반말투로 변환하는 기술입니다.

## 기술 설명
일부 단어 치환, 문장의 서술어 변환에만 그치지 않고 원 문장의 의미를 유지한 채 문장의 구조를 변환합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/dynamic-styling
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
    |  `input`  | String (**필수**)| 변환 요청 원문 텍스트 |
    |  `mode` | String (**필수**)    | 스타일링 모드 ('kids' : 카즈모드) |
    |  `appid` | String (**필수**)    | 호출 단말 ID or 호출 어플리케이션 ID ('NIPA') |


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