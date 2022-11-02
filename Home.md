Welcome to the this-letter-backend wiki!
## this-letter
여러 사람들의 마음을 편지에 적어 공개일에 자신들의 맴버에게 공개하는 행운의 편지 적는 프로젝트입니다.

## ERD(MYSQL)
- 유저 테이블
- - userid
- - email
- - password
- - nickname
- - phonenumber
- - secondcertifi
- - groupids
- 편지 테이블
- - getuserid
- - senduserid
- - letterid
- - lettertitle
- - letternickname
- - lettercontent
- 그룹 테이블
- - groupid
- - groupname
- - ownerid
- - opendate
- - userIds 

## 파일 구조
```
src
 ┣ group
 ┃ ┣ dto
 ┃ ┣ group.controller.spec.ts
 ┃ ┗ group.controller.ts
 ┣ letter
 ┃ ┣ dto
 ┃ ┣ letter.controller.spec.ts
 ┃ ┗ letter.controller.ts
 ┣ user
 ┃ ┣ dto
 ┃ ┣ user.controller.spec.ts
 ┃ ┗ user.controller.ts
 ┣ app.controller.spec.ts
 ┣ app.controller.ts
 ┣ app.module.ts
 ┣ app.service.ts
 ┗ main.ts
```