# 1. 서비스 이용 신청

### 1. 아래 두 가지 방식 중 택일하여 계정을 생성합니다.
* 지니랩스 계정을 사용 (SSO 방식 로그인)  
  **지니랩스 계정을 사용하여 LETS를 이용하시는 것을 권장 드리고 있습니다.​**  
  \- 지니랩스 계정 생성 : https://genielabs.ai/account/signUp

* 서비스 이용 신청 메일 발송  
  필수 항목 작성 후 담당자에게 메일로 제출해 주시면, 자체심사 후 계정 발급 메일을 발송해 드립니다.​  
  \- 필수 항목 : 사용자 성명, 연락처, 소속 기관, 사용 목적  
  \- LETS 담당자 메일 주소 :​ [jonghyuck.yoon@algograp.com](mailto:jonghyuck.yoon@algograp.com)​​​, [hayoung.lee@algograp.com](mailto:hayoung.lee@algograp.com)​​​(참조)  

     \* 메일 제목 예시) [KT MIDEUM LETS] 서비스 이용 신청

### 2. 로그인 방법
  지니랩스 계정 로그인 (Genielabs LOGIN버튼 클릭) 또는 별도 발급받으신 계정과 초기 비밀번호를 통해 로그인 가능합니다.  

* [믿:음 LETS URL : https://aiapi.genielabs.ai/lets-kit](https://aiapi.genielabs.ai/lets-kit)

  \* 업무용 PC를 통해 내부망으로 접근 시 보안프로그램과 보안정책으로 인해 파일 업로드 등의 일부 기능이 정상 동작하지 않을 수 있습니다.  
     외부망을 사용하는 별도 PC를 이용하시는 것을 권장 합니다.


# 2. 프로젝트 생성
NLU 응용 서비스를 개발하기 위한 프로젝트를 생성하고 관리합니다. 이후 학습데이터 및 실험과 연동됩니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/2435a91f-fc2c-42db-a77a-c9d630f8f1b9">

1. 프로젝트 생성 버튼을 클릭하여 생성 팝업을 호출합니다.​
2. 서비스 목적에 맞는 프로젝트 내용을 기입하여 [저장] 버튼을 클릭합니다.​  
> * Sentence Classification : 의도 분류 등의 classification task ([의도 분류 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=22))​  
> * Sentence Tagging Task : 개체명 인식 등의 task ([개체명 인식 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=24))​
> * General Text 2 Text : 문장 요약, QA, 문장 추출등 다양한 task​


# 3. Raw Corpus 관리
기수집된 Raw Corpus를 관리하고 이를 이용하여 이후 학습에 필요한 학습데이터 생성에 사용할 수 있습니다. ​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/4a9f836d-fb62-486a-b970-da4211545ae1">

1. 파일 업로드가 가능한 샘플 양식을 다운로드 합니다. (UTF-8 인코딩 csv 파일)​
2. 새로운 Raw Corpus 파일을 생성합니다. ( 개행 처리 등 기본적인 전처리를 진행하는 것을 권장합니다. )​
3. 그리드에서 Corpus 명칭 및 설명을 수정한 후 저장할 수 있습니다.​
4. 상세페이지에서 [공유여부]를 '공유'로 설정하면, 다른 사용자가 학습데이터 생성 시 해당 데이터를 활용할 수 있도록 공유할 수 있습니다.​


# 4. 학습 데이터 관리
기존에 생성한 학습데이터를 조회하고, 새로운 학습데이터를 생성할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/549d9608-20d4-4041-b1eb-45efe3fc64ab">

1. 새로운 학습데이터를 생성합니다.​
2. 해당 학습데이터의 상세페이지로 이동합니다.​
3. 해당 학습데이터를 삭제합니다.


## 4-1. 학습 데이터 관리 – 생성
새로운 학습 데이터를 생성할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/897cede3-d16f-4062-859f-2d8f8d145953">

1. 생성할 학습 데이터 명칭 및 상세 설명을 입력합니다.​
2. 사용자가 생성한 프로젝트를 선택하여 그에 맞는 학습데이터를 생성합니다.​
3. 생성 시 사용할 베이스 데이터를 선택합니다. ​
4. 입력된 정보를 기반으로 새로운 학습데이터를 생성합니다.

> #### 베이스 데이터 타입 ####
>- Raw Corpus   : 사용자가 Raw Corpus에서 등록해 놓은 말뭉치 데이터를 기반으로 학습데이터를 생성합니다.
>- Labeled Data : 기존 학습데이터(Labeled Data) 선택 시 레이블 정보까지 복제하여 새로운 학습데이터로 생성합니다.
>- 직접 업로드    : 빈 학습데이터 생성 후, 상세보기 > 파일변경을 통해 직접 학습데이터 파일을 업로드 합니다.


## 4-2. 학습 데이터 관리 – 데이터 현황
전처리, 레이블 도구 등을 활용하여 학습데이터를 정제하고 리포트 기능을 통해 데이터를 분석할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/3de17b81-2400-4463-ad5e-13bbef6ac689">


1. 학습데이터의 기본 정보를 조회 / 변경하거나 파일 다운로드 및 업로드 할 수 있습니다.​
2. 해당 데이터의 상세 리포트를 확인할 수 있습니다.​
3. 다양한 기능들을 사용하여 데이터 전처리를 진행할 수 있습니다.​
4. 해당 학습데이터에 사용될 레이블을 관리할 수 있습니다.​
5. 데이터 증강 기능을 통해 유사한 문장들을 자동 생성합니다.


## 4-2. 학습 데이터 관리 – 데이터 현황  - 파일 변경
학습데이터 상세정보를 조회하고, 다양한 기능을 활용하여 학습데이터를 완성시켜 나갈 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/681bce18-4584-41a6-9740-566673579718">

1. 데이터 현황에서 [파일변경] 버튼을 통해 학습데이터를 변경할 수 있습니다.​
2. 주의사항에 따라 학습데이터 파일을 업로드 할 수 있습니다.​  
   **학습데이터를 로드하면서 발생할 수 있을 오류를 방지하기 위해 개행문자 제거 등 전처리를 한 파일을 업로드 해 주세요.​**
3. 각 다운스트림 태스크에 맞는 샘플파일을 다운로드 할 수 있습니다.​
4. 준비된 파일을 업로드 하여 기존 데이터와 교체할 수 있습니다.​


### 학습데이터 구성 시 유의사항
1.  **최소 200 row 이상으로 데이터를 구성해야 정상적으로 학습이 진행될 수 있습니다.​**  
데이터가 너무 적은 경우, Fine Tuning에 문제가 발생할 수 있습니다.​
2. **레이블 별로 학습데이터를 고르게 구성해 주세요.​**  
레이블 별 데이터가 편중되어 있으면 모델의 성능에 영향을 끼칠 수 있습니다.​  
특히, Tagging Task(개체명 인식 등) 에서는 여러 문장에 고르게 태그가 분포되어 있으면 좋습니다.​  
또한 _레이블 별 너무 적은 데이터가 구성되어 있는 경우, 학습데이터 분리 시 문제가 발생할 수 있습니다.​_
3. **학습에 영향을 줄 수 있는 이모티콘 또는 기호는 제거해 주세요.​**  
LETS의 기능을 사용하여 전처리 하거나, 직접 처리 후 업로드가 가능합니다.​

​
## 4-3. 학습 데이터 관리 – Classification Task

### 데이터 보기
학습데이터를 직접 편집하고 레이블링 할 수 있습니다. ([의도 분류 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=22))​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/20d426f1-aff9-4310-80e5-72289f1f7c9c">

1. 그리드에서 텍스트 및 레이블을 직접 편집할 수 있습니다.​
2. 한 줄 추가 또는 미리 작성된 문서를 업로드하여 추가할 수 있습니다. ( 텍스트 – 레이블 구조의 데이터만 가능 )​
3. 수정된 학습데이터를 저장하여 실제 파일에 반영합니다.​

### 레이블 관리
레이블을 등록하고 관리할 수 있습니다. 학습데이터 편집창에서는 미리 등록된 레이블만 설정 가능합니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/784858b5-4252-4304-9dc2-f751748d92b9">


1. 파일 업로드 및 삭제 / 저장할 수 있습니다.​
2. 그리드에서 레이블 및 대표 예제를 편집할 수 있습니다.​
​
​
## 4-4. 학습 데이터 관리 – Tagging Task

### 데이터 보기
학습데이터를 편집하고 레이블을 할당할 수 있습니다. ([개체명 인식 설명 보기](https://genielabs.ai/techspace/detail?domain=nlp&contentsSeq=24))​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/e12780bc-5c15-4cbb-99cc-9a145c4d5422)">

1. 해당 Text에 대한 태깅 툴을 활성화 합니다.
2. 그리드에서 더블클릭을 통해 텍스트 및 레이블을 직접 편집할 수도 있습니다. ( \<text:tag\> 구조만 가능합니다. )​
3. 한 줄 추가 또는 미리 작성된 문서를 업로드하여 추가할 수 있습니다. ( 텍스트 – 레이블 구조의 데이터만 가능 )​
4. 수정된 학습데이터를 저장하여 실제 파일에 반영합니다. ​


### 레이블 관리
Sentence tagging task 사용할 태그를 관리합니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/144076ba-5e53-4139-9036-8184195a38c0">

1. [기본 태그 가져오기]를 통해 자주 사용하는 6개의 기본 태그를 셋팅할 수 있습니다.​  
   - 해당 태그는 샘플이며, 해당 태그에 해당하는 학습데이터가 포함되어 있어야 합니다.​  
   - 학습데이터 생성 시 [raw corpus] 에 기본 6개 샘플을 학습할 수 있는 기본 데이터를 가져와 사용할 수 있습니다.​
2. 파일 업로드 및 삭제 / 저장할 수 있습니다.​
3. 그리드에서 태그 및 설명, 색상을 편집할 수 있습니다.​
​

### 태깅 툴
학습데이터의 레이블을 클릭하여 태깅 툴을 활성화 합니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/78188489-0251-4f3d-81c0-eb3f5483a08f">

1. 텍스트 드래그 및 우클릭 하여 태깅할 수 있습니다.​
2. 레이블 관리에서 등록된 태그를 표시합니다.​
3. 태깅 내용을 학습데이터 그리드에 적용합니다. 태깅 후 그리드에서 [저장] 버튼을 통해 학습데이터에 반영할 수 있습니다.​
​
​
## 4-5. 학습 데이터 관리 – General Text 2 Text

### 데이터 보기
학습데이터를 직접 편집하고 레이블링 할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/72ad96dd-8c70-4a58-8e89-116301a6680d">

1. 그리드에서 텍스트 및 레이블을 직접 편집할 수 있습니다.​
2. 한 줄 추가 또는 미리 작성된 문서를 업로드하여 추가할 수 있습니다. ( 텍스트 – 레이블 구조의 데이터만 가능 )​
3. 수정된 학습데이터를 저장하여 실제 파일에 반영합니다.​  


#### General Text 2 Text 태스크에서는 다양한 학습데이터 pair를 이용해 자유롭게 원하는 서비스를 만들 수 있습니다.​

>- 예제) QA Task    
> <img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/6d61c572-1f73-4481-b935-5931bfaf29c2">  

>- 예제) 일상대화 요약
> <img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/f285d870-7e1f-4bcc-904e-b9b6950a7f58">



# 5. 모델 실험​
프로젝트단위로 실험(파인튜닝 학습)을 진행하고 선택해여 서비스로 배포할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/385786e2-8064-4140-ade7-67de2c5b05d3">

1. 프로젝트를 선택하여 생성된 학습 실험 목록을 확인할 수 있습니다.​  
2. 여러 개의 학습 실험을 체크하여 성능을 비교할 수 있습니다.​  
3. 실험 탐색 버튼을 통해 실험 시작 및 상세 리포트를 확인할 수 있습니다.​
​
​
## 5-1. 모델 실험 - 생성​
새로운 실험(파인튜닝 학습) 을 생성할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/3127c037-6eec-479a-9169-63d6821cb746">
 
1. ​​​학습 실험에 대한 설명을 입력할 수 있습니다.
2. 등록되어 있는 엔진 및 학습데이터를 선택하여 새로운 학습 실험을 생성합니다.​ 


## 5-2. 모델 실험 – 학습 파라미터 확인 및 실험 실행​
학습 파라미터를 설정하고 학습을 실행합니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/f89b1437-b891-483b-9131-a4d02e817798">  

1. 학습에 적용할 파라미터를 수정할 수 있습니다.
2. 선택된 학습데이터를 [학습데이터] 와 [성능테스트 데이터] 로 분리할 비율을 설정합니다.​  
성능테스트 데이터 비율이 0이 아닌 경우, 학습 완료 후 자동으로 [성능테스트]가 진행됩니다.​
3. 실험 상태에 따라 ‘학습 시작’, ‘학습 대기/학습 진행중’, ‘학습완료’ 등을 확인할 수 있습니다.​
4. 해당 학습 인스턴스의 로그를 확인할 수 있습니다.


## 5-3. 모델 실험 – 실험 리포트
완료된 학습결과를 바탕으로 실험 리포트 및 성능테스트, 서비스 배포 등을 진행할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/66606b42-2f1a-4a1c-977d-a14881fa6c4b">

1. 학습 완료된 모델을 사용하여 성능 테스트(배치)를 진행할 수 있습니다.​
2. 해당 실험의 모델을 사용한 서비스 인스턴스를 생성하여 실제 추론 서비스로 사용할 수 있습니다.  
배포 시 [학습/추론 인스턴스 관리] 페이지로 이동하며, 인스턴스 생성 완료 후 [모델 업로드]를 클릭하여 해당 모델을 장착합니다.


## 5-4. 모델 실험 – 모델 성능테스트
실험 리포트에서 [모델 성능 테스트] 버튼을 통해 성능테스트 화면으로 진입할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/324ce4ee-1cc5-4c68-b3c5-d70b7c26950d">

1. 실험 설정 시 [성능테스트 데이터 비율]에 따라 분리된 데이터로 자동 테스트가 진행됩니다.​  
추가 테스트를 진행하기 위해 [신규 테스트] 버튼을 통해 파일을 업로드하고 모델 테스트를 진행할 수 있습니다.​
2. [테스트 결과] 버튼을 통해 상세 테스트 결과를 확인할 수 있습니다.​


# 6. 학습/추론 인스턴스 관리
사용자가 생성한 학습 및 서비스 인스턴스를 관리할 수 있습니다.​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/15eae01e-7e9f-4d78-a5bf-04092648649f">

1. **학습 실험에서 [서비스 배포] 클릭 시, 자동으로 서비스 인스턴스가 생성됩니다.  
생성 완료 시 [업로드]버튼을 클릭하여​ 모델을 업로드 후, API를 통해 추론서비스를 사용하실 수 있습니다.​**
2. 실제 추론서비스를 실시간으로 테스트할 수 있습니다.​
3. 해당 서비스를 사용하기 위한 URL을 확인할 수 있습니다. 


# 7. 서비스 API 호출
사용자가 배포한 서비스 인스턴스를 호출하여 추론서비스를 요청할 수 있습니다.​

## Request

1. Base URL : https://aiapi.genielabs.ai/lets-api + 서비스 추론 URL (NLU 인스턴스 관리에서 확인 가능)​
2. Method : POST​

3. Request Header  

Name | Type | Description​
---- | ---- | ---- 
Content-Type | String (**필수**) | "application/json"​
clientId| String (**필수**) | 사용자의 Client ID (‘API Key 및 사용량 관리’ 메뉴에서 확인 가능)
timestamp | String (**필수**) | Timestamp 값 (yyyyMMDD24hhmmssSSS)​
clientSignature | String (**필수**) | Signature 값 (사용자의  Client ID와 Client Secret으로 생성)​

4. Request Body (JSON 객체)​  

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


### Request​ - 호출 예제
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


### Request​ - 실제 호출 샘플​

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


### Request - JAVA 코드
timestamp 및 clientSignature 생성 JAVA 코드 _(다른 언어 코드 필요 시, 담당자(jonghyuck.yoon@algograp.com)에게 문의해 주세요.)_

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


### Request - Python 코드
timestamp 및 clientSignature 생성 Python 코드 _(다른 언어 코드 필요 시, 담당자(jonghyuck.yoon@algograp.com)에게 문의해 주세요.)_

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


## Response​
사용자가 배포한 서비스 인스턴스를 호출하여 추론서비스를 요청할 수 있습니다.​

### 1. 의도 분류​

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

### 2. 개체명 인식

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

### 3. General Text 2 Text​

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
    <td>입력 문장 + 출력 문장의 토큰 개수 (General Text 2 Text의 경우 입력 문장 토큰수와 같음)</td>
  </tr>
  <tr>
    <td colspan="3">data</td>
    <td>JSON Array</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2">result</td>
    <td>String</td>
    <td>결과 텍스트</td>
  </tr>
</table>

```
{​
    "resultCode": "0000",​
    "result": "Execute Service Instance Success!",​
    "input_token_count": 34,
    "total_token_count": 34,
    "data": [​
        {​
            "result": "상대가 예전에는 머리가 좋다고 생각했었는데 교육을 받아보니 잔머리만 늘어난 느낌이라고 한다"
        }​
    ]
}​
```



# 8. API 사용량 관리
LETS의 사용량을 확인할 수 있습니다. (학습, 추론 서비스 등)​

<img width="950" alt="image" src="https://github.com/ktgenielabs/guide/assets/69575531/cf6232f2-a345-4123-86d5-e4556f4b32e4">

1. API를 통한 서비스 호출 시 사용되는 CLIENT 정보를 확인할 수 있습니다.​
2. 기간별로 사용자의 학습 사용량을 확인할 수 있습니다.​  
   * 학습 사용량 = 학습 문장 토큰 수 * Epoch