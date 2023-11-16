## Overview
사용자가 입력한 문장에서 개체명(사전명)을 분류하는 기술입니다.

## 기술 설명
개체명 인식(Named Entity Recognition)은 말 그대로 이름을 가진 개체를 인식하는 것으로, 어떤 이름을 의미하는 단어를 보고 그 단어가 어떤 유형인지를 인식하는 기술입니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=24)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/named-entity-recognition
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
    |  `utterance`  | String (**필수**)| 개체명 인식에 사용할 입력 문장(Max Length: 500) |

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
      <td>개체(사전명)</td>
    </tr>
    <tr>
      <td><code>utterance</code></td>
      <td>String</td>
      <td>요청 텍스트</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"serviceInstanceId" : "hma18it", "utterance":"이날 고립됐다가 강원도 소방서에 구조된 인원은 98명에 이른다." }' https://aiapi.genielabs.ai/kt/nlp/named-entity-recognition
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/named-entity-recognition"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"serviceInstanceId" : "hrma18it", "utterance":"이날 고립됐다가 강원도 소방서에 구조된 인원은 98명에 이른다."}) 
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
  "input_token_count": 20, 
  "total_token_count": 20, 
  "data": [{
      "result": "TD-B O OG-B OG-I O O QT-B O",
      "utterance": "이날 고립됐다가 강원도 소방서에 구조된 인원은 98명에 이른다."
    }]
}
```

***
