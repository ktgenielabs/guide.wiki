## Overview
입력된 문장에 대해 각 단어 간의 의존 관계 분석 및 의존 관계 레이블을 제공하는 기술입니다.

## 기술 설명
어순이 고정적이지 않고 문장 성분의 생략이 빈번한 한국어에 적합한 의존 구문 분석 방법론을 사용합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=115)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/syntax-analysis
- Method: `POST`
- Request Header
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `Content-Type`  | String (**필수**)| `"application/json"` |
    |  `x-client-key` | String (**필수**)    | Genielabs에서 발급받은 client-key |
    |  `x-auth-timestamp` | String (**필수**)    | Timestamp 값 (`yyyyMMDD24hhmmssSSS`) |
    |  `x-client-signature` | String (**필수**)    | Signature 값 (genielabs에서 발급받은 client-id와 client-secret으로 생성)<br>([참고.AI API 사용방법](https://github.com/ktgenielabs/guide/wiki/AI-API-사용-방법)) |

- Request Body (`JSON` 객체)<table>
  <th colspan="2"> Name </th>
  <th> Type </th>
  <th> Description </th>
  <tr>
    <td rowspan="2">data</td>
    <td>src</td>
    <td>String (<b>필수</b>)</td>
    <td>구문 분석 요청할 일반 텍스트 또는 파일을 Base64로 인코딩한 문자열 (256자 제한)</td>
  </tr>
  <tr>
    <td>srcType</td>
    <td>String (<b>필수</b>)</td>
    <td>요청 타입 ("T" : 일반 텍스트, "F" : 파일을 Base64로 인코딩)</td>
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

- Response Body (`JSON` Array)
    <table>
    <tr>
      <td colspan="3"><b>Name</td>
      <td><b>Type</td>
      <td><b>Description</td>
    </tr>
    <tr>
      <td colspan="3"><code>resultcode</code></td>
      <td>String</td>
      <td>결과: 0000(정상), 9001(서비스 내부 오류), 9999(기타 오류)</td>
    </tr>
    <tr>
      <td colspan="3"><code>resultMessage</code></td>
      <td>String</td>
      <td>결과 메시지</td>
    </tr>
    <tr>
      <td colspan="3"><code>data</code></td>
      <td>JSON</td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="5"></td>
      <td colspan="2"><code>dependency</code></td>
      <td>JSON Array</td>
      <td> </td>
    </tr>
    <tr>
      <td rowspan="4"></td>
      <td><code>INDEX</code></td>
      <td>Number</td>
      <td>인덱스</td>
    </tr>
    <tr>
      <td><code>WORD_FORM</code></td>
      <td>String</td>
      <td>단어</td>
    </tr>
    <tr>
      <td><code>HEAD</code></td>
      <td>Number</td>
      <td>지배소 인덱스</td>
    </tr>
    <tr>
      <td><code>DEPREL</code></td>
      <td>String</td>
      <td>의존관계 레이블</td>
    </tr>
    </table>

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client_key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"data":{"src" : "덕분에 우리 과학의 미래가 밝습니다.", "srcType" : "T"}}' https://aiapi.genielabs.ai/kt/nlp/syntax-analysis
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/syntax-analysis"
   headers = {
        "x-client-key":f"{client_key}",
        "x-client-signature":f"{signature}",
        "x-auth-timestamp": f"{timestamp}",
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"data":{"src" : "덕분에 우리 과학의 미래가 밝습니다.", "srcType" : "T"}}) 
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
  "resultCode":"200",
  "resultMessage":"Success",
  "data": {
    "dependency": [
      { 
        "INDEX": 1, 
        "WORD_FORM": "덕분에",
        "HEAD": 5,
        "DEPREL":"NP_AJT"
      },
      { 
        "INDEX": 2, 
        "WORD_FORM": "우리",
        "HEAD": 3,
        "DEPREL":"NP"
      },
      { 
        "INDEX": 3, 
        "WORD_FORM": "과학의",
        "HEAD": 4,
        "DEPREL":"NP_MOD"
      },
      { 
        "INDEX": 4, 
        "WORD_FORM": "미래가",
        "HEAD": 5,
        "DEPREL":"NP_SBJ"
      },
      { 
        "INDEX": 5, 
        "WORD_FORM": "밝습니다.",
        "HEAD": 0,
        "DEPREL":"VP"
      }
    ]
  }
}
```

***
