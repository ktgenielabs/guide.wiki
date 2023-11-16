## Overview
사용자가 전달한 텍스트의 문법을 교정하는 기술입니다.

## 기술 설명
한국어 교정 기술은 Large AI를 활용하여 문장의 오류를 수정 교정해주는 기술입니다. 자체적인 응용으로의 활용 뿐 아니라 다양한 응용의 전처리/후처리 단계에서 활용할 수 있습니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=135)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/grammar-checker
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
    |  `text`  | String Array(**필수**)| 교정 필요 문장 |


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
      <td colspan="2"><code>resultCnt</code></td>
      <td>Number</td>
      <td>결과 index 수</td>
    </tr>
    <tr>
      <td colspan="2"><code>input_token_count</code></td>
      <td>Number</td>
      <td>입력 문장의 토큰 개수</td>
    </tr>
    <tr>
      <td colspan="2"><code>completion_token_count</code></td>
      <td>String</td>
      <td>출력 문장의 토큰 개수</td>
    </tr>
    <tr>
      <td colspan="2"><code>total_token_count</code></td>
      <td>String</td>
      <td>입력 문장의 토큰 개수와 출력 문장의 토큰 개수의 합</td>
    </tr>
    <tr>
      <td colspan="2"><code>text</code></td>
      <td>String Array</td>
      <td>입력 문장</td>
    </tr>
    <tr>
      <td colspan="2"><code>result</code></td>
      <td>JSON</td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>correction</code></td>
      <td>String Array</td>
      <td>교정 결과</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"text" : ["영어회화를 공부 해 보고 싶은데", "해운대아쿠아리움", "안뇽"]}' https://aiapi.genielabs.ai/kt/nlp/grammar-checker
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/grammar-checker"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text" : ["영어회화를 공부 해 보고 싶은데", "해운대아쿠아리움", "안뇽"]}) 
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
  "code": "200", 
  "message": "Success", 
  "resultCnt": 3,
  "input_token_count": 17, 
  "completion_token_count": 19, 
  "total_token_count": 36, 
  "result": {
    "correction": [
      "영어 회화를 공부해 보고 싶은데,",
      "해운대 아쿠아리움.",
      "안녕?"
    ]
  },
  "text" : [
    "영어회화를 공부해 보고싶은데,",
    "해운대아쿠아리움.",
    "안뇽"
  ]
}
```

***
