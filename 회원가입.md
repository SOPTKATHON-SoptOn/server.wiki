### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /user/signup| 회원가입|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
"user_name": "정효원", 
"user_part":"server", 
"user_id":"zz11",
"user_birth":"971012", 
"password":"1234", 
"user_fn":"OB",
"user_score":""
}
```
* user_name : 회원 이름
* user_part : 회원 소속 파트
* user_id : 사용자 아이디
* user_birth : 회원 생일
* password : 사용자 비밀번호
* user_fn : 기수 "YB" / "OB"
* user_score: 출석점수 -> 기본값 2점 (5분~59분 지각시 -0.5, 1시간 ~ 결석시 -1)


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공"
}
```

#### ㅤ
### < Fail >

- 아이디 중복

```json
{
    "status": 400,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```
### ㅤ
### ㅤ