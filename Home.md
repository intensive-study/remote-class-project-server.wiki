# 1. API 기본정보

## 1-1. Auth Service (회원 탈퇴만 추가하면 될 것 같아요)

| 메서드 | 요청 URL                       | RequestBody | ResponseBody | 역할                                             | 토큰 |
| :----: | :----------------------------- | :-------: | :-------: | :-----------------------------------------------: |:------:|
|  POST  | `/signup`                      |   email, name, password (All string)    | userId(string), name(string), userRole(enum)   | 회원가입   | X |
|  POST  | `/login`                       |   email, password (All string)   | grantType, accessToken, refreshToken, accessTokenExpireDate (All string)    |로그인                                          | X |
|  POST  | `/reissue                  `   |  accessToken, refreshToken (All string)   |  grantType, accessToken, refreshToken, accessTokenExpireDate (All string)  |토큰 재발급                                     | O |


## 1-2. Admin Service (URL 수정 예정입니다.)

| 메서드 | 요청 URL                       | RequestBody | ResponseBody | 역할                                             | 토큰 |
| :----: | :----------------------------- | :-------: | :-------: | :-----------------------------------------------: |:------:|
|  GET  | `/admin`                      |   -   | userId, name, userRole   | [admin]가입한 전체 회원의 모든 정보 호출   | O |
|  GET  | `/admin/<userId>`                       |   -    | grantType, accessToken, refreshToken, accessTokenExpireDate    |[admin]해당 아이디에 해당하는 회원 정보 조회                                          | O |

## 1-3. User Service

| 메서드 | 요청 URL                       | 출력 포맷 | 설명                                             |
| :----: | :----------------------------- | :-------: | :----------------------------------------------- |
|  GET   | `/admin/users`                 |   json    | [admin]가입한 전체 회원의 모든 정보 호출         |
|  GET   | `/admin/users/<username>`      |   json    | [admin]username에 해당하는 회원 정보 조회        |
|  PUT   | `/admin/activate/<username>`   |   json    | [admin]pathvariable로 전달된 유저 활성화         |
|  PUT   | `/admin/deactivate/<username>` |   json    | [admin]pathvariable로 전달된 유저 비활성화       |
|  POST  | `/signup`                      |   json    | username, password, nickname을 활용하여 회원가입 |
|  POST  | `/login`                       |   json    | username, password, nickname을 활용하여 로그인 |
|  GET   | `/users/me`                    |   json    | 로그인한 회원(본인)의 정보 조회                  |
|  POST  | `/users/me`                    |   json    | 로그인한 회원(본인)의 정보(username, password, nickname, activated) 수정|
|  GET   | `/users/ranking`               |   json    | 전체 회원들의 점수 랭킹 조회                     |


## 1-4. Lecture Service (완료)

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/lecture/<lectureId>`                 |   json    | 개별 강의 조회                              |
|  POST  | `/lecture`                             |   json    | 강의 생성                                   |
|  PUT   | `/lecture`                             |   json    | 강의 수정                              |
| DELETE | `/lecture/<lectureId>`                 |   json    | lectureId에 해당하는 강의 삭제                |
|  GET  | `/lecture/list`                  |   json    | 강의 전체 목록 조회                            |
|  GET   | `/lecture/list/<categoryId>`         |   json    | 카테고리 별 강의 조회                       |


## 1-5. Student Service (완료)

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  POST  | `/student`                             |   json    | 수강 신청                                   |
| DELETE | `/student/<lectureId>`                 |   json    | lectureId에 해당하는 강의 수강 취소            |
|  GET  | `/student/list`                  |   json    | 회원이 수강하는 강의 목록 조회                            |
|  GET   | `/student/<lectureId>`         |   json    | 강의를 수강하는 학생들 목록 조회                       |


## 1-6. Review Service

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/admin/category`                      |   json    | [admin]전체 카테고리 조회                   |
|  POST  | `/admin/category`                      |   json    | [admin]카테고리 추가                        |
|  PUT   | `/admin/category`                      |   json    | [admin]카테고리명 수정                      |
| DELETE | `/admin/category/<categoryNum>`        |   json    | [admin]categoryNum에 해당되는 카테고리 삭제 |
|  GET   | `/quiz/`                               |   json    | 문제 전체 조회                              |
|  GET   | `/quiz/category`                       |   json    | 전체 카테고리 조회                          |
|  GET   | `/quiz/category/<categoryNum>`         |   json    | 카테고리 별 문제 조회                       |
|  GET   | `/quiz/<quizNum>`                      |   json    | 개별 문제 조회                              |
|  POST  | `/quiz`                                |   json    | 문제 생성                                   |
|  PUT   | `/quiz`                                |   json    | 문제 내용 수정                              |
| DELETE | `/quiz/<quizNum>`                      |   json    | quizNum에 해당되는 문제 삭제                |
|  POST  | `/quiz/user/solution`                  |   json    | 문제 풀이 서비스                            |

## 1-7. Payment Service

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/admin/category`                      |   json    | [admin]전체 카테고리 조회                   |
|  POST  | `/admin/category`                      |   json    | [admin]카테고리 추가                        |
|  PUT   | `/admin/category`                      |   json    | [admin]카테고리명 수정                      |
| DELETE | `/admin/category/<categoryNum>`        |   json    | [admin]categoryNum에 해당되는 카테고리 삭제 |


## 1-8. Point Service

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/admin/category`                      |   json    | [admin]전체 카테고리 조회                   |
|  POST  | `/admin/category`                      |   json    | [admin]카테고리 추가                        |
|  PUT   | `/admin/category`                      |   json    | [admin]카테고리명 수정                      |
| DELETE | `/admin/category/<categoryNum>`        |   json    | [admin]categoryNum에 해당되는 카테고리 삭제 |


<br/>

# 2. 요청변수(2-4 ~ 2-8 작성)

Request body가 필요한 API의 내용을 기록했습니다.

### 공통 Header (회원가입/로그인 제외)

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

<br/>

## 2-1. 회원가입

### URL: POST /signup

### Request Body

| 요청 변수명 |  타입  | 필수 여부 | 기본값 | 설명            |
| :---------: | :----: | :-------: | :----: | :-------------- |
|  username   | String |     Y     |        | 사용자 이름     |
|  password   | String |     Y     |        | 사용자 비밀번호 |
|  nickname   | String |     N     |        | 사용자 별명     |

```json
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명"
}
```

### Response

```
status : 201
```

### Response Body

|   응답 변수명   |  타입   | 필수 여부 | 기본값 | 설명                  |
| :-------------: | :-----: | :-------: | :----: | :-------------------- |
|    username     | String  |     Y     |        | 사용자 이름           |
|    password     | String  |     Y     |        | 사용자 비밀번호       |
|    nickname     | String  |     N     |        | 사용자 별명           |
|    activated    | Boolean |     Y     |  true  | 사용자 계정 활성 여부 |
|   totalScore    | Double  |     Y     |  0.0   | 사용자 통합 점수      |
| authorityDtoSet |   Set   |     Y     |        | 사용자의 권한정보     |


```json
{
    "username": "나의 이름",
    "password": "암호화된 나의 비밀번호",
	"nickname": "나의 별명",
    "activated": true,
    "totalScore": 0.0,
    "authorityDtoSet": [
        {
            "authorityName": "ROLE_USER"
        }
    ]
}
```

<br/>

## 2-2. 로그인

### URL: POST /login


### Request Body

| 요청 변수명 |  타입  | 필수 여부 | 기본값 | 설명            |
| :---------: | :----: | :-------: | :----: | :-------------- |
|  username   | String |     Y     |        | 사용자 이름     |
|  password   | String |     Y     |        | 사용자 비밀번호 |
|  nickname   | String |     N     |        | 사용자 별명     |

```json
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명"
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 |  타입  | 필수 여부 | 기본값 | 설명      |
| :---------: | :----: | :-------: | :----: | :-------- |
|    token    | String |     Y     |        | 토큰 정보 |
|    userId    | Long |     Y     |        | 유저 아이디 |

```json
{
    "token": "토큰 문자열",
    "userId" : "유저 아이디"
}
```

<br/>

## 2-3. 회원 정보 수정

### URL: PUT /users/me

### Request Body

| 요청 변수명 | 타입    | 필수 여부 | 기본값 | 설명            |
| ----------- | ------- | --------- | ------ | --------------- |
| username    | String  | Y         |        | 사용자 이름     |
| password    | String  | Y         |        | 사용자 비밀번호 |
| nickname    | String  | Y         |        | 사용자 별명     |
| activated   | boolean | Y         |  true      | 계정 활성 여부  |

```
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명",
    "activated" : true
}
```

### Response
```
status : 200
```

### Response Body

|   응답 변수명   |  타입   | 필수 여부 | 기본값 | 설명                  |
| :-------------: | :-----: | :-------: | :----: | :-------------------- |
|    username     | String  |     Y     |        | 사용자 이름           |
|    password     | String  |     Y     |        | 사용자 비밀번호       |
|    nickname     | String  |     N     |        | 사용자 별명           |
|    activated    | Boolean |     Y     |  true  | 사용자 계정 활성 여부 |


```json
{
    "username": "나의 이름",
    "password": "암호화된 나의 비밀번호",
	"nickname": "나의 별명",
    "activated": true,
}
```

<br/>

## 2-4. 강의 생성

### URL: POST /lecture

### Request Body

| 요청 변수명 | 타입          | 필수 여부 | 기본값 | 설명             |
| ----------- | ------------- | --------- | ------ | ---------------- |
| title       | String        | Y         |        | 새로운 강의 주제 |
| description | String        | Y         |        | 새로운 강의 설명 |
| price       | Integer       | Y         |        | 강의 가격        |
| startDate   | LocalDateTime | Y         |        | 강의 시작일      |
| endDate     | LocalDateTime | Y         |        | 강의 종료일      |
| categoryId  | Integer       | Y         |        | 강의 카테고리 id |

```
{
    "title": "강의 주제",
    "description": "강의 설명",
    "price": 강의 가격,
    "startDate": "yyyy-MM-ddTHH:mm:ss",
    "endDate": "yyyy-MM-ddTHH:mm:ss",
    "categoryId": 강의 카테고리
}
```

### Response

```
status : 201
```

### Response Body

| 응답 변수명 | 타입          | 필수 여부 | 기본값  | 설명             |
| ----------- | ------------- | --------- | ------- | ---------------- |
| lectureId   | Integer       | Y         |         | 강의 id          |
| title       | String        | Y         |         | 새로운 강의 주제 |
| description | String        | Y         |         | 새로운 강의 설명 |
| price       | Integer       | Y         |         | 강의 가격        |
| startDate   | LocalDateTime | Y         |         | 강의 시작일      |
| endDate     | LocalDateTime | Y         |         | 강의 종료일      |
| categoryId  | Integer       | Y         |         | 강의 카테고리 id |
| lecturer    | Integer       | Y         | 본인 ID | 강의 생성자의 id |

```
{
    "lectureId": 강의 id,
    "title": "강의 주제",
    "description": "강의 설명",
    "price": 강의 가격,
    "startDate": "yyyy-MM-ddTHH:mm:ss",
    "endDate": "yyyy-MM-ddTHH:mm:ss",
    "categoryId": 강의 카테고리
    "lecturer": 강의자 id
}
```

<br>

## 2-5. 강의 수정

### URL: PUT /lecture

### Request Body

| 요청 변수명 | 타입          | 필수 여부 | 기본값 | 설명                |
| ----------- | ------------- | --------- | ------ | ------------------- |
| lectureId   | Integer       | Y         |        | 수정 원하는 강의 ID |
| title       | String        | Y         |        | 새로운 강의 주제    |
| description | String        | Y         |        | 새로운 강의 설명    |
| price       | Integer       | Y         |        | 강의 가격           |
| startDate   | LocalDateTime | Y         |        | 강의 시작일         |
| endDate     | LocalDateTime | Y         |        | 강의 종료일         |
| categoryId  | Integer       | Y         |        | 강의 카테고리 id    |

```
{
    "lectureId": 강의 ID,
    "title": "수정할 강의 주제",
    "description": "수정할 강의 설명",
    "price": 수정할 강의 가격,
    "startDate": "yyyy-MM-ddTHH:mm:ss",
    "endDate": "yyyy-MM-ddTHH:mm:ss",
    "categoryId": 수정할 강의 카테고리
}
```

### Response

```
status : 200
```

### Response Body

| 응답 변수명 | 타입          | 필수 여부 | 기본값 | 설명             |
| ----------- | ------------- | --------- | ------ | ---------------- |
| lectureId   | Integer       | Y         |        | 강의 id          |
| title       | String        | Y         |        | 새로운 강의 주제 |
| description | String        | Y         |        | 새로운 강의 설명 |
| price       | Integer       | Y         |        | 강의 가격        |
| startDate   | LocalDateTime | Y         |        | 강의 시작일      |
| endDate     | LocalDateTime | Y         |        | 강의 종료일      |
| categoryId  | Integer       | Y         |        | 강의 카테고리 id |
| lecturer    | Integer       | Y         |        | 강의 생성자의 id |

```
{
    "lectureId": 강의 id,
    "title": "수정된 강의 주제",
    "description": "수정된 강의 설명",
    "price": 수정된 강의 가격,
    "startDate": "yyyy-MM-ddTHH:mm:ss",
    "endDate": "yyyy-MM-ddTHH:mm:ss",
    "categoryId": 수정된 강의 카테고리
    "lecturer": 강의자 id
}
```

<br>

## 2-6. 강의 삭제

### URL: Delete /lecture/`<quizNum>`



### Response

```
status : 200
```

### Response Body

```
"lecture id : 1{#lectureId} 삭제 완료"
```
오류 처리 1 (수정필요)
_Method Request body에 필수로 지정된 매개 변수가 없는 경우 “BAD_REQUEST_ARGUMENT-400”의 BAD_REQUEST 상태를 반환한다._


<BR>

## 2-7. 수강 신청

### URL: POST /student

### Request Body

| 요청 변수명 | 타입    | 필수 여부 | 기본값 | 설명           |
| ----------- | ------- | --------- | ------ | -------------- |
| lectureId   | Integer | Y         |        | 신청할 강의 ID |

```
{
    "lectureId": 강의 ID
}
```

### Response

```
status : 201
```

### Response Body

| 응답 변수명 | 타입    | 필수 여부 | 기본값 | 설명      |
| ----------- | ------- | --------- | ------ | --------- |
| studentId   | Integer | Y         |        | 수강 id   |
| lectureId   | Integer | Y         |        | 강의 id   |
| userId      | Integer | Y         |        | 수강자 id |

```
{
    "studentId": 수강 ID,
    "lectureId": 강의 ID,
    "userId": 수강자 ID
}
```

<br>

## 2-8. 수강 취소

### URL: Delete /student/`<lectureId>`



### Response

```
status : 200
```

### Response Body

```
"lecture id : 1{#lectureId} 수강 취소"
```




<br/>

# 3. 공통 오류
### 공통 오류 처리 1

Method Request body에 필수로 지정된 매개 변수가 없는 경우 “BAD_REQUEST_ARGUMENT-400”의  BAD_REQUEST 상태를 반환한다.

```json
{
    "status": "BAD_REQUEST",
    "code": "BAD_REQUEST_ARGUMENT-400",
    "message": "메소드 호출 시 전달 값이 올바르지 않습니다."
}
```

### 공통 오류 처리 2

정상적이지 않은 전달 값을 가지거나 SQL을 수행할 수 없는 경우 “NOT-ACCEPTABLE-QUERY-ERR-406”의  NOT_ACCEPTABLE 상태를 반환한다.

```json
{
    "status": "NOT_ACCEPTABLE",
    "code": "NOT-ACCEPTABLE-QUERY-ERR-406",
    "message": "해당 명령을 수행할 수 없습니다. (SOL 수행 실패)"
}
```

### 공통 오류 처리 3

주어진 ID에 해당하는 값이 없을 때, “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

```json
{
    "status": "NOT_FOUND",
    "code": "ID-NOT-EXIST-ERR-404",
    "message": "해당 ID를 가진 데이터가 없습니다."
}
```

### 공통 오류 처리 4

퀴즈 작성자가 아닌 사용자가 수정 또는 삭제하는 경우, “NON-AUTHORITATIVE-ERR-203”의 NON_AUTHORITATIVE_INFORMATION 상태를 반환한다.

```json
{
    "status": "NON_AUTHORITATIVE_INFORMATION",
    "code": "NON-AUTHORITATIVE-ERR-203",
    "message": "수정 / 삭제 권한이 없습니다."
}
```