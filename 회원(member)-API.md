## 목차
* [회원 기능](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#회원-등록)
  + [회원 등록](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#회원-등록)
  + [회원정보 조회(단건)](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#회원정보-조회단건-조회)
  + [회원정보 수정](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#회원정보-수정)
  + [회원정보 삭제](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#회원정보-삭제)
* [로그인 기능](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#로그인-기능)
  + [로그인](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#로그인)
  + [이메일 중복확인](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#이메일-중복확인)
  + [로그아웃](https://github.com/GagiMarket/gagi/wiki/%ED%9A%8C%EC%9B%90(member)-API#로그아웃)


# 회원 기능
## 회원 등록
### Request
#### URL 
```http
POST /api/v1.0/members
Host: localhost:8080
```

#### Parameter
|Name|Type|Description|Required|
|:---:|:---:|:---:|:---:|
|memberEmail|String|회원 이메일|true|
|memberPw|String|회원 비밀번호|true|
|memberPhoneNumber|String|전화번호|true|
|memberAddress|String|주소|true|

#### Example
```http
POST http://localhost:8080/api/v1.0/members
```

* **Body**
```json
{
  "memberEmail": "im1004@gagi.com",
  "memberPw": "gagi1004",
  "memberPhoneNumber": "010-1234-5678",
  "memberAddress": "가지동"
}
```

### Response
```http
200 OK
```

## 회원정보 조회(단건 조회)
### Request
#### URL 
```http
GET /api/v1.0/members/{memberEmail}
Host: localhost:8080
```

#### Example
```http
GET http://localhost:8080/api/v1.0/members/im1004@gagi.com
```

### Response
```http
200 OK
```

```json
{
  "memberEmail": "im1004@gagi.com",
  "memberPw": "gagi1004",
  "memberPhoneNumber": "010-1234-5678",
  "memberAddress": "가지동"
}
```

## 회원정보 수정
### Request
#### URL 
```http
PUT /api/v1.0/members/{memberEmail}
Host: localhost:8080
```

#### Parameter
|Name|Type|Description|Required|
|:---:|:---:|:---:|:---:|
|memberEmail|String|회원 이메일|true|
|memberPw|String|회원 비밀번호|true|
|memberPhoneNumber|String|전화번호|true|
|memberAddress|String|주소|true|

#### Example
```http
PUT http://localhost:8080/api/v1.0/members/im1004@gagi.com
```

### Response
* **Success**
```http
200 OK
```

* **Fail**
```http
401 UNAUTHORIZED
```

## 회원정보 삭제
### Request
#### URL 
```http
DELETE /api/v1.0/members/{memberEmail}
Host: localhost:8080
```

#### Example
```http
DELETE http://localhost:8080/api/v1.0/members/im1004@gagi.com
```

### Response
* **Success**
```http
200 OK
```

* **Fail**
```http
401 UNAUTHORIZED
```

# 로그인 기능
## 로그인
### Request
#### URL
```http
POST /api/v1.0/members/login
Host: localhost:8080
```

#### Parameter
|Name|Type|Description|Required|
|:---:|:---:|:---:|:---:|
|memberEmail|String|회원 이메일|true|
|memberPw|String|회원 비밀번호|true|

#### Example
```http
POST http://localhost:8080/api/v1.0/members/login
```

* **Body**
```json
{
  "memberEmail": "im1004@gagi.com",
  "memberPw": "gagi1004"
}
```

### Response
* **Success**
```http
200 OK
```

* **Fail**
```http
401 UNAUTHORIZED
```

## 이메일 중복확인
### Request
#### URL
```http
GET /api/v1.0/members/duplicated/{memberEmail}
Host: localhost:8080
```

#### Example
```http
GET http://localhost:8080/api/v1.0/members/duplicated/im1004@gagi.com
```

### Response
* **Success**
```http
200 OK
```

* **Fail**
```http
409 CONFLICT
```

## 로그아웃
### Request
#### URL
```http
GET /api/v1.0/members/logout
Host: localhost:8080
```

#### Example
```http
GET http://localhost:8080/api/v1.0/members/logout
```

### Response
* **Success**
```http
200 OK
```

* **Fail**
```http
401 UNAUTHORIZED
```

