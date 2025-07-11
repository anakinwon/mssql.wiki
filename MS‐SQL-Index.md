# DB-Index


00. 샘플 테이블 생성
```
USE DB_ADM;

DROP TABLE DBO.USER_INFO ;
CREATE TABLE DBO.USER_INFO 
( USER_NO int Not Null
, USER_NM varchar(100)
, ZIP_NO VARCHAR(5)
);
```

10. 클러스터드 PK만들기 - Default 값으로, PK 생성 시 옵션을 선택하지 않으면 자동으로 생성 됨.
```
-- ALTER TABLE dbo.user_info DROP CONSTRAINT user_info_pk; 
ALTER TABLE dbo.user_info ADD CONSTRAINT user_info_pk  PRIMARY KEY CLUSTERED (user_no) ON [db_adm];
```

20. 비클러스터드 PK만들기
```
-- ALTER TABLE dbo.user_info DROP CONSTRAINT user_info_pk; 
ALTER TABLE dbo.user_info ADD CONSTRAINT user_info_pk  PRIMARY KEY NONCLUSTERED (user_no) ON [db_adm];
```


30. 클러스터드 Index 만들기 - 클러스터 index는 테이블 당 1개만 만들 수 있음.
```
-- DROP INDEX USER_INFO_X02 ON dbo.user_info;
CREATE CLUSTERED INDEX USER_INFO_X02 ON dbo.user_info (USER_NM) WITH (ONLINE = ON) ON [db_adm];
```

40. 비클러스터드 Index 만들기
```
-- DROP INDEX USER_INFO_X03 ON dbo.user_info;
CREATE NONCLUSTERED INDEX USER_INFO_X03 ON dbo.user_info (ZIP_NO) WITH (ONLINE = ON) ON [db_adm];
```