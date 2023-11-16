## Overview
사용자가 전달한 뉴스 텍스트를 요약하는 기술입니다.

## 기술 설명
뉴스 요약에 특화된 기술로서 뉴스의 핵심 내용을 적절하게 요약하여 전체 기사를 읽어보지 않고도 요약문을 통해 내용을 이해할 수 있습니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=136)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/summarize-news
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
    |  `text`  | String (**필수**)| 뉴스 텍스트 |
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
	-d '{"text" : "대구,경북혈액원은 17일 북구 상원동에서 헌혈의 집 포항센터 이전 개소식을 개최했다. 이날 이전 개소식에는 이강덕 포항시장을 비롯해 조남선 혈액 관리본부장, 이건문 대구,경북혈액원장, 류시문 대한적십자사 경북지사 회장 등이 참석해 행사를 함께 축하했다. 수혈이 필요한 환자들의 건강과 생명을 보호할 수 있는 수혈 체제는 오직 헌랄을 통해서만 얻을 수 있으며, 현재 우리나라는 다른 나라에 비해 급속한 저출산, 고령화로 인해 헌혈자는 지속해서 감소하는 반면 수혈자는 계속 증가하고 있다. 이번 이전 개소로 생명을 살리는 헌혈에 참여하는 시민의 편의를 증대하고, 접근성 향상과 시설 내 노후장비 교체로 안정성이 제고돼 많은 시민이 헌혈에 참여할 것으로 기대된다. 이강덕 시장은 전 연령층이 헌혈에 자발적으로 동참할 수 있도록 헌혈 참여 문화의 기반을 조성하고 인프라를 개선할 뿐만 아니라 코로나 19로부터 안전한 환경을 조상하는 등 활성화를 위해 최선을 다하겠다고 말했다.", "beam_size" : 3 }' https://aiapi.genielabs.ai/kt/nlp/summarize-news
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/summarize-news"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text" : "대구,경북혈액원은 17일 북구 상원동에서 헌혈의 집 포항센터 이전 개소식을 개최했다. 이날 이전 개소식에는 이강덕 포항시장을 비롯해 조남선 혈액 관리본부장, 이건문 대구,경북혈액원장, 류시문 대한적십자사 경북지사 회장 등이 참석해 행사를 함께 축하했다. 수혈이 필요한 환자들의 건강과 생명을 보호할 수 있는 수혈 체제는 오직 헌랄을 통해서만 얻을 수 있으며, 현재 우리나라는 다른 나라에 비해 급속한 저출산, 고령화로 인해 헌혈자는 지속해서 감소하는 반면 수혈자는 계속 증가하고 있다. 이번 이전 개소로 생명을 살리는 헌혈에 참여하는 시민의 편의를 증대하고, 접근성 향상과 시설 내 노후장비 교체로 안정성이 제고돼 많은 시민이 헌혈에 참여할 것으로 기대된다. 이강덕 시장은 전 연령층이 헌혈에 자발적으로 동참할 수 있도록 헌혈 참여 문화의 기반을 조성하고 인프라를 개선할 뿐만 아니라 코로나 19로부터 안전한 환경을 조상하는 등 활성화를 위해 최선을 다하겠다고 말했다.", "beam_size" : 3}) 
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
  "input_token_count": 286, 
  "completion_token_count": 72, 
  "total_token_count": 358, 
  "result": {"summary": "대구,경북혈액원은 17일 북구 상원동에서 이강덕 포항시장을 비롯해 조남선 혈액 관리본부장, 이건문 대구,경북혈액원장, 류시문 대한적십자사 경북지사 회장 등이 참석한 가운데 헌혈의 집 포항센터 이전 개소식을 개최했다."}
  "text" : "대구,경분핼액원은 ... 말했다."
}
```

***
