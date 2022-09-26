## Overview
입력된 문장에 대해 각 단어 간의 의존 관계 분석 및 의존 관계 레이블을 제공하는 기술입니다.

## 기술 설명
어순이 고정적이지 않고 문장 성ㅇ분의 생략이 빈번한 한국어에 적합한 의존 구문 분석 방법론을 사용합니다. 자세한 설명은 [**GenieLabs**](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

## Request 
- Base URL: https://aiapi.genielabs.ai/kt/nlp/syntax-analysis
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
    |  `src`  | String (**필수**)| 구문 분석 요청할 일반 텍스트 또는 파일을 Base64로 인코딩한 문자열 (1024자 제한) |
    |  `srcType` | String (**필수**)    | 요청 타입 ("T" : 일반 텍스트, "F" : 파일을 Base64로 인코딩) |


## Response
- Status Code
    |   Code   |     Description      |
    | -------- | -------------------- |
    |  `200`  | 요청 성공 |
    |  `400`  | parameters 설정 오류 |
    |  `401`  | 권한 없음 |
    |  `500`  | 시스템 에러 |

- Response Body (`JSON` Array)
    |   Name   |     Type        |            Description            |
    | -------- | --------------- | --------------------------------- |
    |  `INDEX`  | Number | 인덱스 |
    |  `WORD_FORM` | String | 단어 |
    |  `HEAD` | Number | 지배소 인덱스 |
    |  `DEPREL` | String | 의존관계 레이블 |

## Sample
### Request
- curl 명령어 사용 시,
   ``` shell
   curl -k --header 'x-client-key: {client-key}'
   	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"src" : "ew0KICAgICJjbGllbnRLZXkiOiAiYWFhYTEyMzQtYmJiNTY3LWNjYzg5MC1kZGRkMTIzNCIsDQogICAgInNpZ25hdHVyZSI6ICIyMGQ0MzA3OWZlMDIyNDUyOTEwMjAwZGM3NDQ0NTNlOTNjN2VhYzU2OTdjMDliNWZkODkyZWQxYjAyNzE3MjRlIiwNCiAgICAicmVxdWVzdERhdGVUaW1lIjogIjIwMjEwMjE3MTAyMzU5MzM0IiwNCiAgICAiZGF0YSI6IHsNCiAgICAgICAgInVzZXJJZCI6ICJ1c2VyMSIsDQogICAgICAgICJyZWNTZXEiOiAxLA0KICAgICAgICAiYmFzZTY0d2F2IjogIg0KICAgIH0NCn0NCg==", "srcType" : "F" }' https://aiapi.genielabs.ai/kt/nlp/syntax-analysis
   ```
- python 사용 시,
   ``` python
   import json
   import requests
   url = "https://aiapi.genielabs.ai/kt/nlp/emotion-analysis"
   headers = {
        "x-client-key":"{apiKey}",
        "x-client-signature":"{signature}",
        "x-auth-timestamp": "{timestamp}"],
        "Content-Type": "application/json",
        "charset": "utf-8",
    }   
   body = json.dumps({"src" : "ew0KICAgICJjbGllbnRLZXkiOiAiYWFhYTEyMzQtYmJiNTY3LWNjYzg5MC1kZGRkMTIzNCIsDQogICAgInNpZ25hdHVyZSI6ICIyMGQ0MzA3OWZlMDIyNDUyOTEwMjAwZGM3NDQ0NTNlOTNjN2VhYzU2OTdjMDliNWZkODkyZWQxYjAyNzE3MjRlIiwNCiAgICAicmVxdWVzdERhdGVUaW1lIjogIjIwMjEwMjE3MTAyMzU5MzM0IiwNCiAgICAiZGF0YSI6IHsNCiAgICAgICAgInVzZXJJZCI6ICJ1c2VyMSIsDQogICAgICAgICJyZWNTZXEiOiAxLA0KICAgICAgICAiYmFzZTY0d2F2IjogIg0KICAgIH0NCn0NCg==", "srcType" : "F"}) 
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
