nGrinder 3.5.2 supports Webhook for specific events. A very simple configuration allows you to use it.
Let's go to see how to use the nGrinder webhook.

# 1. Webhook settings

1. Go to the `webhook settings` menu

<img src="https://user-images.githubusercontent.com/14273601/94457997-4e28af00-01f0-11eb-8cb9-409fe5ee598f.png" width="185" height="385" />


2. Enter the settings below

| name |  description |
| --- | --- |
| **Payload URL** | The URL called when the webhook is triggered. All requests are requested by POST method |
| **Content Type** | Content type of webhook request, `application/json` and `application/x-www-form-urlencoded` are supported |
| **Start** | Determine if webhook is triggered at the start of the test. |
| **Finish** | Determine if webhook is triggered at the finish of the test. |
| **Active** | Determine if webhook is enabled or not |

<img src="https://user-images.githubusercontent.com/14273601/94458265-ae1f5580-01f0-11eb-9c90-a3dd9c1c943d.png" width="500" height="400" />


3. Check your URL is valid, the validation result will be added to recent activation automatically

<img src="https://user-images.githubusercontent.com/14273601/94451326-34d03480-01e9-11eb-84ea-9f86a554a5fe.png" width="830" height="220" />


# 2. Payload

#### 1. START 


| 필드 | 타입  | 설명 |
| --- | --- | --- |
| createdUserId  | String | User's id who run the test |
| testName  | String |  Test name  |
|  scriptName | String | script name |
|  startTime | String | Test start time |
|  testId | long | Test identifer number |
|  vuser | int | vuer count of test |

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
