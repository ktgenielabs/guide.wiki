## Overview
사용자가 전달한 문학작품 텍스트를 요약하는 기술입니다.

## 기술 설명
문학 작품을 적절하게 요약하고 내용을 요약하는 문장을 만들어 전체 문학 작품을 읽어보지 않고도 요약문을 통해 내용을 이해할 수 있도록 합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=134)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/summarize-literature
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
    |  `text`  | String (**필수**)| 문학작품 텍스트 |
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
	-d '{"text" : "삼층이나 올라와 보니, 그제야 거기가 땅 위였습니다. 좁다란 복도를 지나 고 조그만 방을 셋이나 지나서니까, 거기는 길가 널따란 방이 술청으로 되어 십여 개 따로따로 떨어져 놓여 있는 식탁에 여기저기 서너 명씩 손님이 둘러않아서 술을 먹고 있었습니다. 이 흉악한 놈들이 겉으로는 이렇게 천연스럽게 요릿집을 꾸며서 장사를 하면서 속으로는 단원들의 소굴로 통하는 땅속 길을 파놓고 드나 드는구나! 생각할 때에 상호는 새로이 무서운 것을 느끼었습니다. 그러나 지금의 상호는 순자를 만나는 것, 만나서 뺏어가지고 도망할 것 외 에는 아무것도 생각하는 것이 없었습니다. 어째야 할꼬? 어째야 할꼬? 하면서 무심히 중국 놈의 뒤를 따라가는 상호는 앞서 나가던 중국 놈이 벌써 문 밖의 한길에까지 나갔건마는 고개를 숙이고 생각에 골몰하느라고 걸음걸이에는 정신이 없었습니다. 그때 별안간에 상호의 지나가는 옆에 상에 혼자 앉았던 손님이 한 발을 쑥 내밀자, 상호는 그 발에 걸리어 엎드러질 뻔하였습니다. '앗, 이거 실례하였습니다.' 앉았던 손님이 벌떡 일어나더니 사과의 말을 하면서 엎드러질 뻔한 상호의 손을 잡았습니다. 그리고 극히 작은 소리로 '나요, 나요.' 하고 급하게 속살거렸습니다. 상호가 보니까 천만 뜻밖에 그는 기호였습니다. '웬일이오?' 하고, 기쁜 김에 손을 흔들며 물으니까, '앉으시오. 크게 말 말고 여기 앉으시오.' 하고, 기호는 눈짓을 하여 상호를 그 식탁 앞에 않이었습니다.", "beam_size" : 3 }' https://aiapi.genielabs.ai/kt/nlp/summarize-literature
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/summarize-literature"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"text" : "삼층이나 올라와 보니, 그제야 거기가 땅 위였습니다. 좁다란 복도를 지나 고 조그만 방을 셋이나 지나서니까, 거기는 길가 널따란 방이 술청으로 되어 십여 개 따로따로 떨어져 놓여 있는 식탁에 여기저기 서너 명씩 손님이 둘러않아서 술을 먹고 있었습니다. 이 흉악한 놈들이 겉으로는 이렇게 천연스럽게 요릿집을 꾸며서 장사를 하면서 속으로는 단원들의 소굴로 통하는 땅속 길을 파놓고 드나 드는구나! 생각할 때에 상호는 새로이 무서운 것을 느끼었습니다. 그러나 지금의 상호는 순자를 만나는 것, 만나서 뺏어가지고 도망할 것 외 에는 아무것도 생각하는 것이 없었습니다. 어째야 할꼬? 어째야 할꼬? 하면서 무심히 중국 놈의 뒤를 따라가는 상호는 앞서 나가던 중국 놈이 벌써 문 밖의 한길에까지 나갔건마는 고개를 숙이고 생각에 골몰하느라고 걸음걸이에는 정신이 없었습니다. 그때 별안간에 상호의 지나가는 옆에 상에 혼자 앉았던 손님이 한 발을 쑥 내밀자, 상호는 그 발에 걸리어 엎드러질 뻔하였습니다. '앗, 이거 실례하였습니다.' 앉았던 손님이 벌떡 일어나더니 사과의 말을 하면서 엎드러질 뻔한 상호의 손을 잡았습니다. 그리고 극히 작은 소리로 '나요, 나요.' 하고 급하게 속살거렸습니다. 상호가 보니까 천만 뜻밖에 그는 기호였습니다. '웬일이오?' 하고, 기쁜 김에 손을 흔들며 물으니까, '앉으시오. 크게 말 말고 여기 앉으시오.' 하고, 기호는 눈짓을 하여 상호를 그 식탁 앞에 않이었습니다.", "beam_size" : 3}) 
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
  "input_token_count": 460, 
  "completion_token_count": 51, 
  "total_token_count": 511, 
  "result": {"summary": "상호는 요릿집을 차리고 단원달의 소굴로 통하는 땅속 길을 파놓고 드나드는 흉악한 놈들을 생각할 때마다 새로이 무서운 것을 느꼈다."}
  "text" : "삼층이나 올라와 보니, 그... 눈짓을 하여 상호를 그 식탁 앞에 않이었습니다."
}
```

***