# Mysql Connection
#### 서버 권한이 이미 ROOT 사용자인 경우
`mysql --local-infile -uroot -p`  

<br/>

#### 서버 권한이 일반사용자인 경우
`sudo mysql --local-infile -uuser -p -h 127.0.0.1`

<br/>

#### 일반적인 mysql 포트가 다른 경우
`sudo mysql --local-infile -uuser -p -h 127.0.0.1 -P8450`

<br/>


# Mysql Version Check
`SELECT VERSION();`

<br/>

# Mysql Local Infile 지원 여부 확인
`show variables like '%infile%';`

local_infile 옵션이 "ON"이어야한다.

<br/>

## 만약 "OFF"인 경우, Global설정 적용이 필요함.
`SET GLOBAL local_infile=true;`

Mysql Local Infile 지원 여부 확인 명령어로 "ON"으로 변경되었는지 확인한다.

<br/>


# Import할 CSV파일을 서버 접근 가능한 경로에 미리 scp해놓는다.
'sample.csv'파일을 /data/import 폴더에 이동해놨다고 가정한다.

<br/>

# LOAD DATA LOCAL INFILE 명령어
### 개략적인 LOAD DATA LOCAL FILE 문법
`LOAD DATA LOCAL INFILE '{import할 CSV파일 경로}' INTO TABLE {Import할 대상 테이블명} FIELDS TERMINATED BY '{구분자}' LINE TERMINATED '{개행구분자}' IGNORE 1 ROWS (컬럼명1, 컬럼명2, ....)`

<br/>

### sample.csv파일을 Corporation 테이블에 import한다고 가정한다.
`LOAD DATA LOCAL INFILE '/data/import/sample.csv' INTO TABLE Corporation FIELDS TERMINATED BY ',' LINE TERMINATED '\n' IGNORE 1 ROWS (컬럼명1, 컬럼명2, ....)`

