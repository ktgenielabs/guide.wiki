## Overview
키즈/반말체 기술은 입력 문장을 반말투로 변환하는 기술입니다.

## 기술 설명
일부 단어 치환, 문장의 서술어 변환에만 그치지 않고 원 문장의 의미를 유지한 채 문장의 구조를 변환합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=21)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/dynamic-styling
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
    |  `input`  | String (**필수**)| 변환 요청 원문 텍스트 |
    |  `mode` | String (**필수**)    | 스타일링 모드 ("kids") |
    |  `appid` | String (**필수**)    | 호출 ID ("NIPA") |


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
      <td><b>Name</td>
      <td><b>Type</td>
      <td colspan="2"><b>Description</td>
    </tr>
    <tr>
      <td><code>action</code></td>
      <td>String</td>
      <td colspan="2">v1/styling</td>
    </tr>
    <tr>
      <td rowspan="5"><code>code</code></td>
      <td rowspan="5">String</td>
      <td rowspan="5">결과 코드</td>
      <td> <code>200</code>: 추론 응답 성공 </td>
    </tr>
    <tr>
      <td> <code>400</code>: 필수 파라미터 누락, 입력 텍스트가 0글자인 경우 </td>
    </tr>
    <tr>
      <td> <code>401</code>: Unauthorized </td>
    </tr>
    <tr>
      <td> <code>413</code>: 입력 텍스트 글자수가 너무 많은 경우 </td>
    </tr>
    <tr>
      <td> <code>500</code>: 서버 내부 오류 </td>
    </tr>
    <tr>
      <td rowspan="2"><code>inference_type</code></td>
      <td rowspan="2">String</td>
      <td rowspan="2">불용어 포함여부</td>
      <td> <code>FoundStopword</code>: input에 욕설 등 불용어가 포함된 경우. <code>stylized</code> 값은 입력 문장으로 응답 </td>
    </tr>
      <td> <code>NotFoundStopword</code>: input에 불용어가 미포함된 경우 </td>
    <tr>
    </tr>
    <tr>
      <td><code>input</code></td>
      <td>String</td>
      <td colspan="2">변환 요청한 텍스트</td>
    </tr>
    <tr>
      <td><code>stylized</code></td>
      <td>String</td>
      <td colspan="2">최종 스타일링 적용된 텍스트</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"input" : "강아지는 언제나 귀여운 것 같습니다", "mode" : "kids", "appid" : "NIPA" }' https://aiapi.genielabs.ai/kt/nlp/dynamic-styling
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/dynamic-styling"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"input" : "강아지는 언제나 귀여운 것 같습니다", "mode" : "kids", "appid" : "NIPA"}) 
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
  "input": "강아지는 언제나 귀여운 것 같습니다",
  "stylized": "강아지는 엄청 귀여워"
}
```

***