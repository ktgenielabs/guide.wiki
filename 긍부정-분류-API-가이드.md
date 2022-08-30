## Overview
긍부정 분류 기술은 AI를 활용하여 문장의 전반적인 분위기를 감지할 수 있도록 분류하며, 2개의 서로 다른 감정 상태(긍정, 부정)을 분류하는 기술입니다.

## 기술 설명
GenieLabs [AI Tech Space](https://genielabs.ai/tech/space/introList?boardRegCd=NL)를 참고하세요. 

## Request


## Response


## Sample
### Request
```
curl -k --header 'x-client-key: {apiKey}'
	--header 'x-client-signature: {signature}' --header 'x-auth-timestamp: {timestamp}'
	--header 'Content-Type: application/json' --header 'charset: utf-8'
	-d '{"text" : "재미있게 잘봤습니다 후속편을 기다리게 만드네요", "top_n" : 3 }' https://aiapi.genielabs.ai/kt/nlp/sentiment-analysis
```

### Response
```
{
"code":"200",
  "message":"Success", 
  "text": "재미있게 잘봤습니다 후속편을 기다리게 만드네요"
  "result": {
            "emotion": "positive", 
             "confidences": {"positive": 0.928, "negative": 0.0685},
              "expressions": [
                        "start_offset":0, "length":4,
                        "start_offset":5, "length":5,
                        "start_offset":11, "length":4
               ]
   }
}
```
