nGrinder 3.5.2 supports Webhook for specific events. A very simple configuration allows you to use it.
Let's go to see how to use the nGrinder webhook.

# 1. Webhook settings

#### 1. Go to `webhook settings` menu

<img src="https://user-images.githubusercontent.com/14273601/94449150-bd010a80-01e6-11eb-83c9-7cf46a0f25c5.png" width="181" height="380" />


#### 3. input your settings

<img src="https://user-images.githubusercontent.com/14273601/94451133-02bed280-01e9-11eb-98ce-99c4ae427f18.png" width="530" height="440" />

| name |  description |
| --- | --- |
| **Payload URL** | 웹훅 이 트리거 될 때 호출되는 URL 입니다. 모든 요청은 POST 방식으로 요청됩니다 |
| **Content Type** | 웹훅 요청의 컨텐트 타입입니다. application/json, application/x-www-form-urlencoded 형식이 지원됩니다  |
| **Start** | 체크 시 테스트 시작 시점에 웹훅이 트리거 됩니다 |
| **Finish** | 체크 시 테스트 종료 시점에 웹훅이 트리거 됩니다  |
| **Active** | 웹훅 활성화를 선택합니다  |

#### 3. check validation

<img src="https://user-images.githubusercontent.com/14273601/94451326-34d03480-01e9-11eb-84ea-9f86a554a5fe.png" width="830" height="220" />


# 2. Payload

#### 1. START 


| 필드 | 타입  | 설명 |
| --- | --- | --- |
| createdUserId  | String |   실행 유저 아이디 |
| testName  | String |  테스트 제목  |
|  scriptName | String | 스크립트 이름 |
|  startTime | String | 시작 시간 |
|  testId | long | 테스트 번호 |
|  vuser | int | 가상 유저 수 |

#### 2. FINISH

| 필드 | 타입  | 설명 |
| --- | --- | --- |
| createdUserId  | String |   실행 유저 아이디 |
| testName  | String |  테스트 제목  |
|  scriptName | String | 스크립트 이름 |
|  finishTime | String | 종료 시간 |
|  runTime | String | 수행 시간 |
|  status | String | 종료 상태 |
|  testId | long | 테스트 번호 |
|  errors | long | 에러 수 |
|  executedTests | long | 실행 된 테스트 수 |
|  successfulTests | long | 성공 수 |
|  peakTPS | double | 최고 TPS |
|  TPS | double | 평균 TPS |
|  meanTestTime | double | 평균 테스트 수행 시간 |
|  vuser | int | 가상 유저 수 |


# 3. Check the result
<img src="https://user-images.githubusercontent.com/14273601/94451481-6b0db400-01e9-11eb-9428-720d188848b3.png" width="730" height="580" />
