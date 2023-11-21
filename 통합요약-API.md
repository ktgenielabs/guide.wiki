## Overview

해당 기술은 입력을 받아 한 문장의 형태로 자연스러운 요약문을 만들 수 있습니다.
일반적인 문서 뿐 아니라, 회의록과 같은 특별한 형태의 입력 또한 요약하는 것이 가능합니다.
KT의 초거대 AI 믿:음 기반으로 학습한 모델을 사용하며, KT의 HAC(Hyperscale AI Computing) 서버의 자원을 통하여 서비스를 제공합니다.

## 기술 설명

입력값의 형태에 구애받지 않는 요약문, 풍부한 어휘의 요약문, 핵심내용을 포함한 자연스러운 요약문 등을 생성하는 기능을 제공합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/ecospace/api#NLP)를 참고하세요. 

## Request
- Base URL: https://aiapi.genielabs.ai/kt/nlp/summarize-context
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
    |  `context`  | String (**필수**)| 요약할 텍스트 ( 512 토큰 제한 ) |
    |  `instruct` | Number (**필수**)| 요약 지시어 <br/> ( 1 : 상담대화 요약, 2 : 뉴스 요약, 3 : 문학작품 요약 <br/> 4 : 보고서 요약, 5 : 회의록 요약, 6 : 사설 요약<br/>7 : 간행물 요약, 8 : 나레이션 요약, 9 : 보도자료 요약)|
    |  `beam_size` | Number (선택)| Beam search 값 ( 1~10 범위, 3 default) |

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
    curl -k --header 'x-client-key: {client-key}'--header 'x-client-signature: {signature}'--header 'x-auth-timestamp: {timestamp}' 
    --header 'Content-Type: application/json'--header 'charset: utf-8' -d '{"context" : "2019 비단고을 산꽃축제가 오는 13 일부터 14 일까지 2 일간 금산군 군북면 산꽃벚꽃마을 오토캠핑장에서 개최된다. 첫날 13 일에는 10 시 40 분 개막식을 시작으로 산꽃 술래길 건강걷기대회가 열린다. 인공미가 전혀 가미되지 않은 자연 친화적 4km 코스로 바쁜 일상 속을 탈출, 가족과 연인이 함 께 건강을 챙길 수 있다. 산꽃길 곳곳에는 숲 속의 작은 음악회가 다채롭게 펼쳐져 걷는 동안 산꽃 보는 재미에 듣는 즐거움도 쏠쏠하다. 행사장에서는 가래떡, 소시지 등을 구워 먹을 수 있는 화덕음식체험과 향첩만들기, 이혈체험, 네일아트 등의 산꽃힐링체험이 준비돼 축제의 잔재미를 더한다. 꽃바람 산꽃 콘서트에는 조승구, 진달래, 나건필 등이 출연해 축제의 흥을 보탠다. 보곡산골마을회에서 관람객 대상으로 치킨과 맥주를 판매한다. 14 일에는 금산청년회의소(JC) 주관으로 개최하는 산꽃 술래길 걷기행사와 함께 나아내풍물단의 화전놀이, 어울림 기타, 장구마실 등 문화예술단체의 수준 높은 공연이 산꽃을 배경으로 다채롭게 마련된다. 군은 축제를 찾는 관광객들이 보곡산골에서 산꽃의 아름다움을 만끽할 수 있도록 막바지 행사준비에 만전을 기하고 있다. 한편, 축제가 개최되는 보곡산골은 산벚꽃을 비롯해 조팝나무, 산딸나무, 병꽃나무, 생강나무, 야생화 등이 사계절 꽃을 피워내는 무공해 청정지역으로 몸과 마음이 치유되는 힐링의 공간으로 인기가 높다.", "instruct": 2, "beam_size": 3}' https://aiapi.genielabs.ai/kt/nlp/summarize-context
    ```
    
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/summarize-context"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"context" : "2019 비단고을 산꽃축제'가 오는 13 일부터 14 일까지 2 일간 금산군 군북면 산꽃벚꽃마을 오토캠핑장에서 개최된다. 첫날 13 일에는 10 시 40 분 개막식을 시작으로 산꽃 술래길 건강걷기대회가 열린다. 인공미가 전혀 가미되지 않은 자연 친화적 4km 코스로 바쁜 일상 속을 탈출, 가족과 연인이 함 께 건강을 챙길 수 있다. 산꽃길 곳곳에는 숲 속의 작은 음악회가 다채롭게 펼쳐져 걷는 동안 산꽃 보는 재미에 듣는 즐거움도 쏠쏠하다. 행사장에서는 가래떡, 소시지 등을 구워 먹을 수 있는 화덕음식체험과 향첩만들기, 이혈체험, 네일아트 등의 산꽃힐링체험이 준비돼 축제의 잔재미를 더한다. 꽃바람 산꽃 콘서트에는 조승구, 진달래, 나건필 등이 출연해 축제의 흥을 보탠다. 보곡산골마을회에서 관람객 대상으로 치킨과 맥주를 판매한다. 14 일에는 금산청년회의소(JC) 주관으로 개최하는 산꽃 술래길 걷기행사와 함께 나아내풍물단의 화전놀이, 어울림 기타, 장구마실 등 문화예술단체의 수준 높은 공연이 산꽃을 배경으로 다채롭게 마련된다. 군은 축제를 찾는 관광객들이 보곡산골에서 산꽃의 아름다움을 만끽할 수 있도록 막바지 행사준비에 만전을 기하고 있다. 한편, 축제가 개최되는 보곡산골은 산벚꽃을 비롯해 조팝나무, 산딸나무, 병꽃나무, 생강나무, 야생화 등이 사계절 꽃을 피워내는 무공해 청정지역으로 몸과 마음이 치유되는 힐링의 공간으로 인기가 높다.", "instruct": 2, "beam_size": 3})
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
  "input_token_count": 335,
  "completion_token_count": 33,
  "total_token_count": 368,
  "result": {
    "summary": " 2019 비단고을 산꽃축제'가 오는 13 일부터 14 일까지 2 일간 금산군 군북면 산꽃벚꽃마을 오토캠핑장에서 개최되며, 첫날 13 일에는 10 시 40 분 개막식을 시작으로 산꽃 술래길 건강걷기대회가 열리고 산꽃길 곳곳에는 숲 속의 작은 음악회가 다채롭게 펼쳐져 걷는 동안 산꽃 보는 재미에 듣는 즐거움도 쏠쏠하다."
  }
}
```

