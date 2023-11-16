## Overview
사용자가 전달한 상담대화문 텍스트를 요약하는 기술입니다.

## 기술 설명
생성 요약(Abstractive Summarization) 기술은 AI를 활용하여 뉴스 기사, 멀티턴 대화 등을 요약하는 문장을 생성하는 기술이며, KT가 연구하는 상담대화 요약 생성은 이 중 상담에 특화된 기술입니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=23)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/summarize-consulting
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
    |  `text`  | String (**필수**)| 상담대화 텍스트 |
    |  `beam_size` | Number (선택)    | Beam search 값 (1~10 범위, default=3) |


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
      <td><code>summary</code></td>
      <td>String</td>
      <td>요약결과</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"text" : "고객:예 그렇게 해주세요 상담사:그럼 고객님 현재 팩스 또는 메일로 받아보실 수가 있고요 어느 방법이 편리하십니까 고객:팩스로 보내주시고요", "beam_size" : 3 }' https://aiapi.genielabs.ai/kt/nlp/summarize-consulting
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/summarize-consulting"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text" : "고객:예 그렇게 해주세요 상담사:그럼 고객님 현재 팩스 또는 메일로 받아보실 수가 있고요 어느 방법이 편리하십니까 고객:팩스로 보내주시고요", "beam_size" : 3}) 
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
  "input_token_count": 45, 
  "completion_token_count": 24, 
  "total_token_count": 69, 
  "result": {"summary": "고객이 청구서를 팩스로 받아보길 원하여 팩스로 발송해주었다."}
  "text" : "고객:예 그렇게 해주세요 상담사:그럼 고객님 현재 팩스 또는 메일로 받아보실 수가 있고요 어느 방법이 편리하십니까 고객:팩스로 보내주시고요"
}
```

***