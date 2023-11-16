## Overview
감정 분류(화남 인지) 기술은 상담 대화 도메인에 특화된 기술로써, 상담 중 고객의 감정을 모니터링하여 적절한 대응을 하기 위한 기술입니다.

## 기술 설명
텍스트에 해당하는 감정 정보를 분류하고, 감정 표현부(감정 표현이 잘 드러나는 단어들)의 위치 정보를 추출하여 응답하는 기능을 제공합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=113)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/emotion-analysis
- Method: `POST`
- Request Header
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `Content-Type`  | String (**필수**)| `"application/json"` |
    |  `x-client-key` | String (**필수**)    | Genielabs에서 발급받은 client-key |
    |  `x-auth-timestamp` | String (**필수**)    | Timestamp 값 (`yyyyMMDD24hhmmssSSS`) |
    |  `x-client-signature` | String (**필수**)    | Signature 값 (genielabs에서 발급받은 client-id와 client-secret으로 생성)<br>([참고.AI API 사용방법](https://github.com/ktgenielabs/guide/wiki/AI-API-사용-방법)) |

- Request Body (`JSON` 객체)

    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `text`  | String (**필수**)| 감정 분석할 텍스트 데이터 (1~500자) |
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
    <table>
    <tr>
      <td colspan="2"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="2"><code>code</code></td>
      <td>Number</td>
      <td>결과: 200(정상), 기타(오류)</td>
    </tr>
    <tr>
      <td colspan="2"><code>message</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td colspan="2"><code>text</code></td>
      <td>String</td>
      <td>요청한 텍스트</td>
    </tr>
    <tr>
      <td colspan="2"><code>result</code></td>
      <td>JSON</td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>emotion</code></td>
      <td>String</td>
      <td>감정 분석 결과: anger, neutral</td>
    </tr>
    <tr>
      <td><code>confidences</code></td>
      <td>JSON</td>
      <td>anger과 neutral에 대한 점수를 float 값으로 제공</td>
    </tr>
    <tr>
      <td><code>expressions</code>*</td>
      <td>JSON</td>
      <td>감정 표현부의 문장 내 위치 정보: 단어 시작 인덱스 (start_offset), 단어 길이 (length)</td>
    </tr>
    </table>
    * Request의 <code>top_n</code>이 0 이면 전달하지 않음

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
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
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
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
