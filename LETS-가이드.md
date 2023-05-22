## 1. 서비스 이용 신청

* 서비스 이용 신청 메일 발송

  필수 항목 작성 후 담당자에게 메일로 제출해 주시면, 자체심사 후 계정 발급 메일을 발송해 드립니다.​<br>
   \- 필수 항목 : 사용자 성명, 연락처, 소속 기관, 사용 목적​

  - LETS 담당자 메일 주소 :​<br>
   \* 수신 : [jonghyuck.yoon@algograp.com](mailto:jonghyuck.yoon@algograp.com)​​​<br>
   \* 참조 : [hayoung.lee@algograp.com](mailto:hayoung.lee@algograp.com)​​​

  \* 메일 제목 예시) [KT MIDEUM LETS] 서비스 이용 신청

* 계정 발급 및 로그인

  발급받으신 계정과 초기 비밀번호를 통해 LETS 로그인 가능합니다.​


  - Mi:dm LETS URL : [https://aiapi.genielabs.ai/lets-kit](https://aiapi.genielabs.ai/lets-kit)

  \* kt 업무용 PC를 통해 내부망으로 접근 시 보안프로그램과 보안정책으로 인해 파일 업로드 등의 일부 기능이 정상 동작하지 않을 수 있습니다.  외부망을 사용하는 별도 PC를 이용하시는 것을 권장 합니다.

## 2. 프로젝트 생성

NLU 서비스를 개발하기 위한 프로젝트를 관리합니다. 학습데이터 및 실험과 연동됩니다.​

![image](https://user-images.githubusercontent.com/69575531/211465747-f471ae5b-cac8-4b1c-9da9-068504bc83c0.png)

1. 프로젝트 생성버튼을 클릭하여 생성 팝업을 호출합니다.​

2. 서비스 목적에 맞는 프로젝트 내용을 기입하여 [저장] 버튼을 클릭합니다.​<br>
* Sentence Classification : 의도 분류 등의 classification 서비스 ([의도 분류 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=22))​<br>
* Sentence Tagging Task : 개체명 인식 등의 서비스 ([개체명 인식 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=24))​

## 3. Raw Corpus 관리

수집된 Raw Corpus를 관리하여 학습데이터 생성에 사용할 수 있습니다. ​

![image](https://user-images.githubusercontent.com/69575531/211466083-0a549d78-73d3-42e0-a83b-e549bfe6c31a.png)
1. 파일 업로드가 가능한 샘플 양식을 다운로드 합니다. (UTF-8 인코딩 csv 파일)​
2. 새로운 Raw Corpus 파일을 생성합니다.​
3. 그리드에서 Corpus 명칭 및 설명을 수정한 후 저장할 수 있습니다.​
4. 상세페이지에서 [공유여부]를 '공유'로 설정하면, 모든 사용자가 학습데이터 생성 시 해당 데이터를 사용할 수 있습니다.​

## 4. 학습 데이터 관리
사용자가 생성한 학습데이터를 조회하고, 새로운 학습데이터를 생성할 수 있습니다.​
![image](https://user-images.githubusercontent.com/69575531/211466241-9e4e089d-fe9e-43b3-82cb-80eb6b69645c.png)
1. 새로운 학습데이터를 생성합니다.​
2. 해당 학습데이터의 상세페이지로 이동합니다.​
3. 해당 학습데이터를 삭제합니다.

## 4-1. 학습 데이터 관리 – 생성
새로운 학습 데이터를 생성할 수 있습니다.​
<img width="940" alt="image" src="https://user-images.githubusercontent.com/69575531/211466383-3ecfdbf1-5b67-4f78-8a85-0159137acb15.png">
1. 생성할 학습 데이터 명칭 및 상세 설명을 입력합니다.
2. 사용자가 생성한 프로젝트를 선택하여 그에 맞는 학습데이터를 생성합니다.​
3. 생성 시 사용할 베이스 데이터를 선택합니다. 기존 학습데이터(Labeled Data) 선택 시 레이블 정보까지 복제하여​<br>
새로운 학습데이터로 생성할 수 있습니다.​
4. 입력된 정보를 기반으로 새로운 학습데이터를 생성합니다.

## 4-2. 학습 데이터 관리 – 데이터 현황
선택된 학습데이터의 상세정보를 조회하고, 다양한 기능을 활용하여 학습데이터를 완성시켜 나갈 수 있습니다.​
<img width="939" alt="image" src="https://user-images.githubusercontent.com/69575531/211466559-559517d4-f108-489e-8003-3bd496a3cb6e.png">
1. 학습데이터의 기본정보를 조회 / 변경하거나 파일 다운로드 및 업로드 할 수 있습니다.​
2. 해당 데이터의 상세 리포트를 확인할 수 있습니다.​
3. 다양한 기능들을 사용하여 데이터 전처리를 진행할 수 있습니다.​
4. 해당 학습데이터에 사용될 레이블을 관리할 수 있습니다.​
5. 데이터 증강 기능을 통해 유사한 문장들을 자동 생성합니다.​

## 4-3. 학습 데이터 관리 – 데이터 보기 (의도 분류)​
학습데이터를 직접 편집하고 레이블링 할 수 있습니다. ([의도 분류 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=22))​
<img width="940" alt="image" src="https://user-images.githubusercontent.com/69575531/211466780-9477f600-e055-4571-a64d-d24fca2198c4.png">
1. 그리드에서 텍스트 및 레이블을 직접 편집할 수 있습니다.​
2. 한 줄 추가 또는 미리 작성된 문서를 업로드하여 추가할 수 있습니다. ( 텍스트 – 레이블 구조의 데이터만 가능 )​
3. 수정된 학습데이터를 저장하여 실제 파일에 반영합니다.​

## 4-4. 학습 데이터 관리 – 데이터 보기 (개체명 인식)​
개체명 인식 학습데이터의 레이블 클릭 시 태깅 툴을 활성화 합니다. ([개체명 인식 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=24))​
<img width="942" alt="image" src="https://user-images.githubusercontent.com/69575531/211466869-9e3bf285-07c3-4c08-acf4-fd03e0a292ee.png">
1. 텍스트 드래그 및 우클릭 하여 태깅할 수 있습니다.
2. 레이블 관리에서 등록된 태그를 표시합니다.​
3. 태깅 내용을 학습데이터 그리드에 적용합니다. ​<br>
태깅 후 그리드에서 [저장] 버튼을 통해 학습데이터에 반영할 수 있습니다.​

## 4-5. 학습 데이터 관리 – 레이블 관리(의도 분류)​
의도를 등록하고 관리할 수 있습니다. 학습데이터에는 등록된 레이블만 설정 가능합니다.​
<img width="939" alt="image" src="https://user-images.githubusercontent.com/69575531/211467023-ddec0492-c342-46e2-a101-82274a78f522.png">
1. 파일 업로드 및 삭제 / 저장할 수 있습니다.
2. 그리드에서 레이블 및 대표 예제를 편집할 수 있습니다.​

## 4-6. 학습 데이터 관리 – 레이블 관리(개체명 인식)​
개체명 인식 태깅에 사용할 태그를 관리할 수 있습니다.​
<img width="937" alt="image" src="https://user-images.githubusercontent.com/69575531/231060542-c65dd66c-2efc-40c6-8733-97f14cf285b7.png">

1. [기본 태그 가져오기]를 통해 자주 사용하는 6개의 기본 태그를 셋팅할 수 있습니다.  
\- 해당 태그는 샘플이며, 해당 태그에 해당하는 학습데이터가 포함되어 있어야 합니다.  
\- 학습데이터 생성 시 [raw corpus] 에 기본 6개 샘플을 학습할 수 있는 기본 데이터를 가져와 사용할 수 있습니다.  
2. 파일 업로드 및 삭제 / 저장할 수 있습니다.
3. 그리드에서 태그 및 설명, 색상을 편집할 수 있습니다.

## 5. 모델 실험​
프로젝트 별 다양한 학습 실험을 진행하고 서비스로 배포할 수 있습니다.​

<img width="937" alt="image" src="https://user-images.githubusercontent.com/69575531/231061496-da62afb0-3f70-4b67-9f19-df115a276570.png">

1. 프로젝트를 선택하여 생성된 학습 실험 목록을 확인할 수 있습니다.​  
2. 여러 개의 학습 실험을 체크하여 성능을 비교할 수 있습니다.​  
3. 실험 탐색 버튼을 통해 실험 시작 및 상세 리포트를 확인할 수 있습니다.​  

## 5-1. 모델 실험 - 생성​
새로운 학습 실험을 생성할 수 있습니다.​

<img width="937" alt="image" src="https://user-images.githubusercontent.com/69575531/211467286-a3bf8e9c-3a44-41a5-b1b6-31987d895e3a.png">
 
1. ​​​학습 실험에 대한 설명을 입력할 수 있습니다.
2. 등록되어 있는 엔진 및 학습데이터를 선택하여 새로운 학습 실험을 생성합니다.​ 


## 5-2. 모델 실험 – 학습 파라미터 확인 및 실험 실행​
학습 파라미터를 설정하고 학습을 실행합니다.​

<img width="939" alt="image" src="https://user-images.githubusercontent.com/69575531/231061801-873a2cf4-eeec-4d9b-ac93-392d56d2d395.png">  

1. 학습에 적용할 파라미터를 수정할 수 있습니다.
2. 실험 상태에 따라 ‘학습 시작’, ‘학습 대기/학습 진행중’, ‘학습완료’ 등을 확인할 수 있습니다.​
3. 해당 학습 인스턴스의 로그를 확인할 수 있습니다.

## 5-3. 모델 실험 – 실험 리포트
완료된 학습 실험 리포트 및 성능테스트, 서비스 배포 등을 진행할 수 있습니다.​

<img width="939" alt="image" src="https://user-images.githubusercontent.com/69575531/211467478-e32b76bf-4303-4776-bffe-70fb4ecb50c5.png">

1. 학습 완료된 모델을 사용하여 성능 테스트(배치)를 진행할 수 있습니다.​
2. 해당 실험의 모델을 사용한 서비스 인스턴스를 생성하여 실제 추론 서비스로 사용할 수 있습니다.<br>
배포 시 [학습/추론 인스턴스 관리] 페이지로 이동하며, 인스턴스 생성 완료 후 [모델 업로드]를 클릭하여 해당 모델을 장착합니다.

## 6. 학습/추론 인스턴스 관리
사용자가 생성한 학습 및 서비스 인스턴스를 관리할 수 있습니다.​

<img width="940" alt="image" src="https://user-images.githubusercontent.com/69575531/231063736-6bb07702-3fbf-484e-963a-caf3d1a3389a.png">

1. 학습 실험에서 [서비스 배포] 클릭 시, 자동으로 서비스 인스턴스가 생성됩니다. 생성 완료 시 [업로드]버튼을 클릭하여​
모델을 업로드 후, API를 통해 추론서비스를 사용하실 수 있습니다.​
2. 실제 추론서비스를 실시간으로 테스트할 수 있습니다.​
3. 해당 서비스를 사용하기 위한 URL을 확인할 수 있습니다. 

## 7. 서비스 API 호출 - Request
사용자가 배포한 서비스 인스턴스를 호출하여 추론서비스를 요청할 수 있습니다.​
1. Base URL : https://aiapi.genielabs.ai/lets-api + 서비스 추론 URL (NLU 인스턴스 관리에서 확인 가능)​
2. Method : POST​
3. Request Header<br>

Name | Type | Description​
---- | ---- | ---- 
Content-Type | String (**필수**) | "application/json"​
clientId| String (**필수**) | 사용자의 Client ID (‘API Key 및 사용량 관리’ 메뉴에서 확인 가능)
timestamp | String (**필수**) | Timestamp 값 (yyyyMMDD24hhmmssSSS)​
clientSignature | String (**필수**) | Signature 값 (사용자의  Client ID와 Client Secret으로 생성)​

4. Request Body (JSON 객체)​<br>

Name | Type | Description​
---- | ---- | ---- 
serviceInstanceId | String (**필수**) | 사용하려는 인스턴스 ID (NLU 인스턴스 관리에서 확인 가능)​
nluType | String (**필수**) | 의도 분류 : 001 ,   개체명 인식 : 002​
apiType | String (**필수**) | 002
utterance | String (**필수**) | 대상 텍스트​

```javascript
{​
        "serviceInstanceId" : "5yb0mxqb"​
        ,"nluType" : "001"​
        ,"apiType" : "002"​
        ,"utterance" : "이번 달 행사하는 상품이 뭐지?"​
 }
```
## 7-1. 서비스 API 호출 - Request​ (호출 예제)
  각 셋팅값을 사용자의 키에 맞게 설정 후 호출 (clientId, signature, timestamp, URL 등)​
1. curl(linux)
```
curl -k --header 'clientId: {clientId}' 
--header 'signature: {signature}' 
--header 'timestamp: {timestamp}'  
--header 'Content-Type: application/json' 
          -d '{"serviceInstanceId" : "{serviceInstanceId}", "nluType" : "{nluType}" , "apiType" : "002", "utterance" : "테스트입니다." }' 
https://aiapi.genielabs.ai/lets-api/service/instance/{nluType}/{serviceInstanceId}/service​
```
2. Python
```python
import json​
import requests​
url = "https://aiapi.genielabs.ai/lets-api/service/instance/{nlutype}/{serviceInstanceId}/service"​
headers = {​
     "clientId": "{clientId}",​
     "signature": "{signature}",​
     "timestamp": "{timestamp}",​
     "Content-Type": "application/json",     ​
 }   ​
body = json.dumps({"serviceInstanceId" : "{serviceInstanceId}", "nluType" : "{nluType}","apiType" : "002", "utterance" : "이 상품은 얼마입니까?"}) ​
response = requests.post(url, data=body, headers=headers, verify=False)​
if response.status_code == 200:​
    try:​
        print(response.json())​
    except json.decoder.JSONDecodeError:​
        print(f'json.decoder.JSONDecodeError occured.\nresponse.text: "{response.text}"')​
else:​
    print(f"response.status_code: {response.status_code}\nresponse.text: {response.text}")​
```

## 7-2. 서비스 API 호출 - Request​ (실제 호출 샘플​)

1. curl(linux)
```
curl -k --header 'clientId: b459a188-ac49-40f8-a8d7-1c5ba145fab' 
--header 'signature: 027fdc1eb25a153ffc6b5bebd848115deb7523c57fa3e12099fa9bd5f3f7e40a' 
--header 'timestamp: 20230102102130901'  
--header 'Content-Type: application/json' 
          -d '{"serviceInstanceId" : "qmu3y9tk", "nluType" : "001" , "apiType" : "002", "utterance" : "테스트입니다." }' 
https://aiapi.genielabs.ai/lets-api/service/instance/001/qmu3y9tk/service​
```
2. Python
```python
import json​
import requests​
url = "https://aiapi.genielabs.ai/lets-api/service/instance/001/qmu3y9tk/service"​
headers = {​
     "clientId":"b459a188-ac49-40f8-a8d7-1c5ba145fa5b",​
     "signature":"027fdc1eb25a153ffc6b5bebd848115deb7523c57fa3e12099fa9bd5f3f7e40a",​
     "timestamp": "20230102102130901",​
     "Content-Type": "application/json",     ​
 }   ​
body = json.dumps({"serviceInstanceId" : "qmu3y9tk", "nluType" : "001","apiType" : "002", "utterance" : "이 상품은 얼마입니까?"}) ​
response = requests.post(url, data=body, headers=headers, verify=False)​
if response.status_code == 200:​
    try:​
        print(response.json())​
    except json.decoder.JSONDecodeError:​
        print(f'json.decoder.JSONDecodeError occured.\nresponse.text: "{response.text}"')​
else:​
    print(f"response.status_code: {response.status_code}\nresponse.text: {response.text}")​
```

## 7-3. 서비스 API 호출 - Request​ (JAVA 코드)
timestamp 및 clientSignature 생성 JAVA 코드 (다른 언어 코드 필요 시, 담당자(jonghyuck.yoon@algograp.com)에게 문의해 주세요.)​
```java
import java.text.SimpleDateFormat;​
import java.util.Date;​
import javax.crypto.Mac;​
import javax.crypto.spec.SecretKeySpec;​
​
 public String makeTimestamp() {​
        SimpleDateFormat simpleDateFormat = new​
                SimpleDateFormat("yyyyMMddHHmmssSSS");​
        Date today = new Date();​
        return simpleDateFormat.format(today);​
    }  ​
  ​
  public String makeSignature(String timestamp, String client_id, String client_secret) {​
        String digest = null;​
        try {​
            SecretKeySpec key = new SecretKeySpec((client_secret).getBytes("UTF-8"), "HmacsSHA256");​
            Mac mac = Mac.getInstance("HmacSHA256");​
            mac.init(key);​
            String digestTarget = client_id + ":" + timestamp;​
            byte[] bytes = mac.doFinal(digestTarget.getBytes("ASCII"));​
            StringBuffer hash = new StringBuffer();​
            for (int i = 0; i < bytes.length; i++) {​
                String hex = Integer.toHexString(0xFF & bytes[i]);​
                if (hex.length() == 1) hash.append('0');​
                hash.append(hex);​
            }​
            digest = hash.toString();​
        } catch (Exception e) {​
            e.printStackTrace();​
        }​
        return digest;​
    }​
```

## 7-4. 서비스 API 호출 - Request​ (Python 코드)
timestamp 및 clientSignature 생성 Python 코드 (다른 언어 코드 필요 시, 담당자(jonghyuck.yoon@algograp.com)에게 문의해 주세요.)​
```Python
import hmac​
import hashlib​

#timestamp 생성​
def getTimestamp(self):​
    timestamp = datetime.now().strftime('%Y%m%d%H%M%S%f')[:-3]​
    return timestamp​

#signature 생성​
def makeSignature(self, mTimeStamp, clientId, clientSecret):​
    secret_key = bytes(clientSecret, "UTF-8")​
    message = bytes(clientId + ":" + mTimeStamp, "UTF-8")​
    return hmac.new(secret_key, message, digestmod=hashlib.sha256).hexdigest()​
```

## 7-5. 서비스 API 호출 - Response​
사용자가 배포한 서비스 인스턴스를 호출하여 추론서비스를 요청할 수 있습니다.​
1. 의도 분류​

<table>
  <tr>
    <th colspan="2">Name</th>
    <th>Type</th>
    <th>Description​</th>
  </tr>
  <tr>
    <td colspan="2">resultCode</td>
    <td>String</td>
    <td>결과: 0000(정상), 기타(오류)</td>
  </tr>
  <tr>
    <td colspan="2">result</td>
    <td>String</td>
    <td>결과 메시지</td>
  </tr>
  <tr>
    <td colspan="2">input_token_count</td>
    <td>Number</td>
    <td>입력 문장의 토큰 개수</td>
  </tr>
  <tr>
    <td colspan="2">total_token_count</td>
    <td>Number</td>
    <td>입력 문장 + 출력 문장의 토큰 개수 (의도분류의 경우 입력 문장 토큰수와 같음)</td>
  </tr>
  <tr>
    <td colspan="2">data</td>
    <td>JSON Array</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2"></td>
    <td>result</td>
    <td>String</td>
    <td>의도명</td>
  </tr>
  <tr>
    <td>confidence​</td>
    <td>float</td>
    <td>의도명 별 추론된 점수 값</td>
  </tr>
</table>

```
{​
    "resultCode": "0000",​
    "result": "Execute Service Instance Success!",​
    "input_token_count": 12,
    "total_token_count": 12,
    "data": [​
        {​
            "result": "상품문의",​
            "confidence": 1​
        },​
        {​
            "result": "AS문의",​
            "confidence": 0​
        },​
        {​
            "result": "재고문의",​
            "confidence": 0​
        }​
    ]​
}​
```

2. 개체명 인식

<table>
  <tr>
    <th colspan="3">Name</th>
    <th>Type</th>
    <th>Description​</th>
  </tr>
  <tr>
    <td colspan="3">resultCode</td>
    <td>String</td>
    <td>결과: 0000(정상), 기타(오류)</td>
  </tr>
  <tr>
    <td colspan="3">result</td>
    <td>String</td>
    <td>결과 메시지</td>
  </tr>
  <tr>
    <td colspan="3">input_token_count</td>
    <td>Number</td>
    <td>입력 문장의 토큰 개수</td>
  </tr>
  <tr>
    <td colspan="3">total_token_count</td>
    <td>Number</td>
    <td>입력 문장 + 출력 문장의 토큰 개수 (개체명인식의 경우 입력 문장 토큰수와 같음)</td>
  </tr>
  <tr>
    <td colspan="3">data</td>
    <td>JSON Array</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="5"></td>
    <td colspan="2">utterence</td>
    <td>String</td>
    <td>요청 텍스트</td>
  </tr>
  <tr>
    <td colspan="2">result</td>
    <td>String</td>
    <td>개체명 인식 결과</td>
  </tr>
  <tr>
    <td rowspan="3"></td>
    <td>entity</td>
    <td>String</td>
    <td>추출된 개체명</td>
  </tr>
  <tr>
    <td>word</td>
    <td>String</td>
    <td>대상 단어</td>
  </tr>
  <tr>
    <td>index</td>
    <td>Array[Number]</td>
    <td>원 문장에서의 위치 index</td>
  </tr>
</table>

```
{​
    "resultCode": "0000",​
    "result": "Execute Service Instance Success!",​
    "input_token_count": 35,
    "total_token_count": 35,
    "data": [​
        {​
            "result": [​
                        {​
                            "entity": "DT", ​
                            "word": "5일", ​
                            "index": [15, 16]​
                        }, ​
                        {​
                            "entity": "TI", ​
                            "word": "오후", ​
                            "index": [18, 19]​
                        }, ​
                        {​
                            "entity": "LC", ​
                            "word": "바쿠", ​
                            "index": [31, 32]​
                        }, ………​
                      ],​
            "utterence": "우리나라의 '김장 문화'가 5일 오후 아제르바이잔 수도 바쿠에서 열린 제8차 유네스코 무형유산위원회에서 인류무형유산으로 등재됐다."
        }​
    ]
}​
```

## 8. API 사용량 관리
학습 실험을 통해 사용한 사용량을 확인할 수 있습니다.​
<img width="941" alt="image" src="https://user-images.githubusercontent.com/69575531/211471324-375e5b3f-17af-4554-a24a-5ef2f209e7e1.png">
1. API를 통한 서비스 호출 시 사용되는 CLIENT 정보를 확인할 수 있습니다.​
2. 기간별로 사용자의 학습 사용량을 확인할 수 있습니다.​<br>
* 학습 사용량 = 학습 문장 토큰 수 * Epoch