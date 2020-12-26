2020-12-24

비밀번호 : 80xjil

[instar_clone DB설계(클릭)](https://aquerytool.com:443/aquerymain/index/?rurl=7ea1ebab-b904-4819-af06-3738c274ba5b)

### DB설계에 관한 의견
* Account_Follow 테이블에 계정주, 팔로잉, 팔로워 번호가 있는데, 
이부분이 B가A를 팔로잉 하면 **insert와 업데이트가 동시**에 이루어져야 함.  
즉 **중복된 데이터**가 생김.(데이터 정합성을 유지하기가 힘듬)
------------------------
☆ Account_Follow 테이블 내용 반영 및 추가 수정사항

2020-12-26

- (수정)계정주 Account번호 이름 변경

- (삭제)팔로워 Account번호 컬럼 삭제

- (추가)생성일 추가

------------------------

* Comment 테이블에 관해서는 설명이 필요.

------------------------
☆ Comment 테이블 내용 수정사항

2020-12-26

- (추가)Account번호 추가

------------------------
[comment테이블 설명](https://drive.google.com/file/d/1hO76BnEtpEzzVQFaNG9DaYzWxHptrv7E/view?usp=sharing)

------------------------