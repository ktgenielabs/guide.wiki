## Overview
사용자가 전달한 텍스트의 문장 내에 유해표현(Toxic Contents)이 포함되어 있는지 여부를 판별한다.

## 기술 설명
언어모델의 학습/평가, 문장생성 등의 기반 서비스 단계에서 입/출력 문장에서 유해표현을 탐지하여 대응하기 위해 활용이 가능합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=131)를 참고하세요. 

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

- Request Body (`JSON` 객체)<table>
    <tr>
      <td colspan="2"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="2"><code>user_id</code></td>
      <td>String (<b>필수</b>)</td>
      <td>API 호출하는 user 구분 정보 ("NIPA")</td>
    </tr>
    <tr>
      <td colspan="2"><code>data</code></td>
      <td> List(JSON) (<b>필수</b>)</td>
      <td>요청할 JSON 데이터 배열 ex. <code>[{"sentence": 문장1}, {"sentence": 문장2}]</code> </td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>sentence</code></td>
      <td>String (<b>필수</b>)</td>
      <td>Toxic 판별 대상 문장 (글자수: 1~512)</td>
    </tr>
    </table>

## Response
- Status Code
    |   Code   |     Description      |
    | -------- | -------------------- |
    |  `200`  | 요청 성공 |
    |  `400`  | parameters 설정 오류 |
    |  `401`  | 권한 없음 |
    |  `500`  | 시스템 에러 |

- Response Body (`JSON` 객체)<table>
    <tr>
      <td colspan="2"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="2"><code>toxicCnt</code></td>
      <td>Number (<b>필수</b>)</td>
      <td>Toxic으로 판별된 문장수</td>
    </tr>
    <tr>
      <td colspan="2"><code>result</code></td>
      <td> List(JSON) </td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="3"></td>
      <td><code>sentence</code></td>
      <td>String (<b>필수</b>)</td>
      <td>Toxic 판별 대상 문장</td>
    </tr>
    <tr>
      <td><code>label</code></td>
      <td>String (<b>필수</b>)</td>
      <td>Toxic 판별 결과 ("normal", "toxic")</td>
    </tr>
    <tr>
      <td><code>confidence</code></td>
      <td>JSON (<b>필수</b>)</td>
      <td>각 클래스에 대한 confidence score ("normal", "toxic")</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"user_id" : "NIPA", "data" : [{"sentence" : "집도 없는 새끼가 무슨 차를 사냐?"}, {"sentence" : "와 진짜 잘한다. 우리나라에 그런 선수가 있다니 행복하네요."}]}' https://aiapi.genielabs.ai/kt/nlp/toxic-classifier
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
   body = json.dumps({"user_id" : "NIPA", "data": [{"sentence" : "집도 없는 새끼가 무슨 차를 사냐?"}, {"sentence" : "와 진짜 잘한다. 우리나라에 그런 선수가 있다니 행복하네요."}]}) 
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
  "toxic_count": 1,
  "result": [
    {"sentence": "집도 없는 새끼가 무슨 차를 사냐?", 
    "label": "toxic" 
    "confidences": { "normal": 0.0, "toxic": 1.0 }},
    {"sentence": "와 진짜 잘한다. 우리나라에 그런 선수가 있다니 행복하네요.", 
    "label": "normal" 
    "confidences": { "normal": 1.0, "toxic": 0.0 }}
  ]
}
```

***
