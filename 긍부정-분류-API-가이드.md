## Overview
긍부정 분류 기술은 AI를 활용하여 문장의 전반적인 분위기를 감지할 수 있도록 분류하며, 2개의 서로 다른 감정 상태(긍정, 부정)을 분류하는 기술입니다.

## 기술 설명
텍스트에 해당하는 긍부정 정보를 분류하고, 긍부정 표현부(긍부정 표현이 잘 드러나는 단어들)의 위치 정보를 추출하여 응답하는 기능을 제공합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=112)를 참고하세요. 

## Request
- Base URL: https://aiapi.genielabs.ai/kt/nlp/sentiment-analysis
- Method: `POST`
- Request Header
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `Content-Type`  | String (**필수**)| `"application/json"` |
    |  `x-client-key` | String (**필수**)    | Genielabs에서 발급받은 client-key |
    |  `x-auth-timestamp` | String (**필수**)    | Timestamp 값 (`yyyyMMDD24hhmmssSSS`) |
    |  `x-client-signature` | String (**필수**)    | Signature 값 (genielabs에서 발급받은 client-id와 client-secret으로 생성)<br>([참고.AI API 사용방법](https://github.com/ktgenielabs/guide/wiki/AI-API-사용-방법)) |

- Request Body Parameters (`JSON` 객체)

    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `text`  | String (**필수**)| 긍부정 분석할 텍스트 데이터 (1~500자) |
    |  `top_n` | Number (선택)    | 긍부정 표현부 추출 개수 (0~5, default:0) |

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
      <td>긍부정 분석 결과: positive, negative</td>
    </tr>
    <tr>
      <td><code>confidences</code></td>
      <td>JSON</td>
      <td>positive와 negative에 대한 점수를 float 값으로 제공</td>
    </tr>
    <tr>
      <td><code>expressions</code>*</td>
      <td>JSON</td>
      <td>긍부정 표현부의 문장 내 위치 정보: 단어 시작 인덱스 (start_offset), 단어 길이 (length)</td>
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
	-d '{"text" : "재미있게 잘봤습니다 후속편을 기다리게 만드네요", "top_n" : 3 }' https://aiapi.genielabs.ai/kt/nlp/sentiment-analysis
    ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/sentiment-analysis"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text": "재미있게 잘봤습니다 후속편을 기다리게 만드네요", "top_n": 3}) 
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
  "text": "재미있게 잘봤습니다 후속편을 기다리게 만드네요",
  "result": {
    "emotion": "positive", 
    "confidences": { "positive": 0.928, "negative": 0.0685 },
    "expressions": [
      { "start_offset":0, "length":4 },
      { "start_offset":5, "length":5 },
      { "start_offset":11, "length":4 }
    ]
  }
}
```

