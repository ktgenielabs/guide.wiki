## Rest API 공통 Header

- Request Header

|       Name         | Description |
| ------------------ | ----------- |
|`x-client-key`      | 클라이언트에게 발급된 API Key 값 |
|`x-auth-timestamp`  | Signature를 생성하는 Time Stamp 값 (yyyyMMDD24hhmmssSSS) |
|`x-client-signature`| 클라이언트가 생성한 Signature 값 (AI API 인증 상세 참고)|
|`Content-Type`      | Application (JSON, Body 파라미터는 각 API 설명서 참고)  |

- Response Header

|       Name         | Description |
| ------------------ | ----------- |
|`Content-Type`      | Application (JSON, Body 상세 내용은 각 API 설명서 참고)|

## AI API 인증 상세

AI API 사용을 위해 AI API 신청시에 생성되는 API Key 및 secret 정보를 통해 인증이 필요합니다.

인증을 위해 생성되는 정보는 다음과 같습니다. 

| Parameter     | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| Client ID     | 사용자별 ID 식별값                                           |
| Client Key    | AI API App 생성시 클라이언트에게 발급되는 Authorization Key. Key 노출시 재발급 가능 |
| Client Secret | Client Key 발급시 함께 발급되는 secret Key                   |

### 클라이언트 Signature 생성 방법

Rest API에서 인증을 사용할 경우, Client ID와 Client Secret 기반으로 생성한 Client Signature를 통해 인증을 진행합니다. 

- Client Signature는 client ID와 Client Secret, 그리고 timestamp 기반으로 HMAC-SHA256알고리즘을 이용하여 생성합니다. 

|                  | Type              | 예시                                                         |
| ---------------- | ----------------- | ------------------------------------------------------------ |
| timestamp        | YYYYMMddHHmmssSSS | 20210101235959483                                            |
| Client Signature | Hex String        | “cb40bffdf0c6a447151468df8c6a511d2b1fa0f2f030734ab668979637dce409” |

* Client Signature 생성을 위한 세부 parameter 값은 다음과 같습니다. 

|                      | Value                       | 예시                                                         |
| -------------------- | --------------------------- | ------------------------------------------------------------ |
| 암호화 메시지 데이터  | Client ID + ":" + timestamp | TEST_CLIENT_ID:20210101235959483                             |
| 암호화 키            | Client Secret               | 8c1b1f08f68414d84ce31a66c2edcc2b43a72407fccc7699fd47c4ffd1b20896 |

* 각 언어별로 Signature를 생성하는 샘플 코드는 다음과 같습니다. 

  * Java

  ```java
  import javax.crypto.Mac;
  import javax.crypto.spec.SecretKeySpec;
  
  # timestamp 생성 함수
  public string getTimeStamp() {
    SimpleDateFormat simpleDateFormat= new SimpleDateFormat("yyyyMMddHHmmssSSS");
    Date today = new Date();
    String timestamp = simpleDateFormat.format(today);
    return timestamp;
  }
  
  # HMAC 기반 Signature 생성 함수
  public String makeSignature(String timestamp, String client_id, String client_secret) {
    String digest = null;
    try {
      SecretKeySpec key = new SecretKeySpec((client_secret).getBytes("UTF-8"), "HmacSHA256");
      Mac mac = Mac.getInstance("HmacSHA256");
      mac.init(key);
      String digestTarget = client_id + ":" +timestamp;
      byte[] bytes = mac.doFinal(digestTarget.getBytes("ASCII"));
      StringBuffer hash = new StringBuffer();
      for(int i = 0; i < bytes.length; i++) {
      	String hex = Integer.toHexString(0xFF & bytes[i]);
        if(hex.length() == 1) hash.append('0');
        hash.append(hex);
      }
      digest = hash.toString();
    } catch(Exception e) {
      e.printStackTrace();
    }
    return digest;
  }
  
  public void signatureTest() {
    String client_id = "TEST_CLIENT_ID";
    String timestamp = getTimeStamp(); 
    String client_secret = "8c1b1f08f68414d84ce31a66c2edcc2b43a72407fccc7699fd47c4ffd1b20896";
  	System.out.println("Signature:"+ makeSignature (client_id, timestamp, client_secret));
  }
  ```

  * Node.js

  ```javascript
  var crypto = require("crypto"); 
  
  # timestamp 생성
  var dateFormat = require("dateformat"); 
  var now = new Date();
  var timestamp = dateFormat(now, "yyyymmddHHMMssl"); #yyyymmddHHMMssl 포맷으로 timestamp 생성
  
  var clientID = "TEST_CLIENT_ID";
  var clientSecret = "8c1b1f08f68414d84ce31a66c2edcc2b43a72407fccc7699fd47c4ffd1b20896";
  
  # HMAC 기반 signature 생성
  var signature = crypto.createHmac("sha256", clientSecret).update(clientID + ":" + timestamp).digest("hex");
  console.log(signature) 
  ```

  * Objective-C

  ```objective-c
  #import <CommonCrypto/CommonCrypto.h>
  
  # Timestamp 생성 함수
  - (NSString*)getTimeStamp{
    NSDateFormatter *dateFormatter = [[NSDateFormatter alloc] init];
    [dateFormatter setDateFormat:@"yyyyMMddhhmmssSSS"];
    NSString *newDate = [dateFormatter stringFromDate:[NSDate date]];
    return newDate;
  }
  
  # HMAC 기반 Signature 생성 함수
  - (NSString*)makeSignature:(NSString *)clientSecret
              clientId:(NSString *)clientId
              timestamp:(NSString *)timestamp {
    NSString *data = [NSString stringWithFormat:@"%@:%@",clientId,timestamp];
    const char *cKey = [clientSecret cStringUsingEncoding:NSASCIIStringEncoding];
    const char *cData = [data cStringUsingEncoding:NSASCIIStringEncoding];
    unsigned char cHMAC[CC_SHA256_DIGEST_LENGTH];
    CCHmac(kCCHmacAlgSHA256, cKey, strlen(cKey), cData, strlen(cData), cHMAC);
  
    NSString * signature = @"";
    for(int i=0;i<CC_SHA256_DIGEST_LENGTH;i++) {
      NSString *hex = [NSString stringWithFormat:@"%X",(0xFF & cHMAC[i])];
      if(hex.length == 1)
      signature = [signature stringByAppendingString:@"0"];
      signature = [signature stringByAppendingString:hex];
    }
    signature = [signature lowercaseString];
    // NSLog(@"signature : %@",signature);
  
  	return signature;
  }
  ```

## Rest API Response Status Code
API 상태 응답 코드는 다음과 같습니다.

| Status Code | Description       |
| ----------- | ----------------- |
| 200         | 요청 성공         |
| 301         | 서비스 유형 전환에 따른 AI API Serving 서비스 URL 변경 (Response Body에 URL 코드 전달) |
| 400         | 파라미터 설정 오류  |
| 401         | 권한 없음          |
| 500         | 시스템 에러        |
