## Overview
사용자가 전달한 텍스트를 사투리 스타일로 변환하는 기술입니다.

## 기술 설명
6종의 사투리로 변환하는 기능을 제공합니다.(표준어, 충청도, 강원도, 전라도, 경상도, 제주도) 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=21)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/dialect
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
    |  `data`  | String (**필수**)| 사투리 스타일 및 변환 요청 텍스트 (글자수: 1~512자) <br> 입력 형식: source-style \| target-style \| source-sentence <br> 예시: "표준어\|충청도\|안녕하세요?"|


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
      <td><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td rowspan="4"><code>code</code></td>
      <td rowspan="4">Number</td>
      <td><code>200</code>: 정상</td>
    </tr>
    <tr>
      <td><code>400</code>: 필수 파라미터 누락 </td>
    </tr>
    <tr>
      <td><code>404</code>: Model Not Found </td>
    </tr>
    <tr>
      <td><code>500</code>: Internal Server Error </td>
    </tr>
    <tr>
      <td><code>message</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td><code>text</code></td>
      <td>String</td>
      <td>요청된 입력 텍스트</td>
    </tr>
    <tr>
      <td><code>prediction</code></td>
      <td>String</td>
      <td>변환된 텍스트</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"data" : "표준어|충청도|저는 운동하는 것을 좋아해요"}' https://aiapi.genielabs.ai/kt/nlp/dialect
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/dialect"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"data" : "표준어|충청도|저는 운동하는 것을 좋아해요"}) 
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
  "text": "표준어에서 충청도 사투리로 변화: 저는 운동하는 것을 좋아해요 =>",
  "prediction": "지는 운동하는 거를 좋아하는구만유"
}
```

***
