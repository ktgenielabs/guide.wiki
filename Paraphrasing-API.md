## Overview
입력된 문장과 유사한 문장을 생성하는 기술입니다.

## 기술 설명
데이터 증강 용도로 활용이 가능하고 생성 문장수, Diversity(생성 문장의 다양성 정도)를 선택할 수 있습니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=114)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/paraphrasing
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
    |  `user_id`  | String (**필수**)| API 호출하는 User 구분 정보 ("NIPA") |
    |  `ret_sentences` | Number (선택)    | 데이터 증강 개수(최대 50개) |
    |  `diversity` | String (선택)    | 생성되는 문장의 유사도 ("1": 변화정도 적게, "2": 변화정도 보통, "3": 변화정도 크게) |
    |  `domain` | String (선택)    | 요청할 서비스 분야 ("1": 발화, "2": 신문기사, "3": 기타) |
    |  `data` | String Array (**필수**)    | 데이터 증강 요청할 문장 (최대 10개, 1~256자) |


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
      <td><code>500</code>: Internal Server Error </td>
    </tr>
    <tr>
      <td><code>503</code>: Prediction Failed </td>
    </tr>
    <tr>
      <td><code>message</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td><code>resultCnt</code></td>
      <td>Number</td>
      <td>결과 index 수</td>
    </tr>
    <tr>
      <td><code>result</code></td>
      <td>List</td>
      <td>데이터 증강된 결과 문장 리스트</td>
    </tr>
    </table>


## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"user_id" : "NIPA", "ret_sentences" : 3, "diversity": "1", "domain": "1",
	"data": ["숙소가 가깝고, 지하철을 타기 편합니다.", "좋은 아침입니다. 행복한 하루 되세요~"]}' https://aiapi.genielabs.ai/kt/nlp/paraphrasing
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/paraphrasing"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"user_id" : "NIPA", "ret_sentences" : 3, "diversity": "1", "domain": "1",
	"data": ["숙소가 가깝고, 지하철을 타기 편합니다.", "좋은 아침입니다. 행복한 하루 되세요~"]}) 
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
  "resultCnt": 2,
  "result": [
    [
      "숙소가 가깝고 지하철을 타기 쉽습니다.",
      "숙소가 가깝고 지하철을 타기에 편리합니다.",
      "숙소가 가깝고 지하철을 타기 편해요."
    ],
    [
      "좋은 아침이에요. 행복한 하루가 되시기 바랍니다!",
      "행복한 아침이네요. 좋은 하루 되시기 바래요.",
      "좋은 아침입니다. 행복한 하루 되시기 바랍니다.!"
    ]
  ]
}
```

***
