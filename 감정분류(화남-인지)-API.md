## Overview
감정 분류(화남 인지) 기술은 상담 대화 도메인에 특화된 기술로써, 상담 중 고객의 감정을 모니터링하여 적절한 대응을 하기 위한 기술입니다.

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
	-d '{"text" : "아까부터 화가 나서 미치겠는데, 어떻게 하지?", "top_n" : 3 }' https://aiapi.genielabs.ai/kt/nlp/emotion-analysis
```

### Response
```
{
"code":"200",
"message":"Success", 
 "text": "아까부터 화가 나서 미치겠는데, 어떻게 하지?",
"result": {
            "emotion": "anger", 
             "confidences": {"anger": 1.4227, "neutral": -1.9582},
              "expressions": [
                        "start_offset":6, "length":2,
                        "start_offset":9, "length":2,
                        "start_offset":11, "length":5
               ]
   }
}
```
