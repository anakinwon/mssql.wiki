<Table 생성>
```
`USE [db_mst]`
`GO`

`/****** Object:  Table [dbo].[MST_USR_PRD_INQIRE_H]    Script Date: 2025-07-01 오후 4:43:06 ******/`
`SET ANSI_NULLS ON`
`GO`

`SET QUOTED_IDENTIFIER ON`
`GO`

`CREATE TABLE [dbo].[MST_USR_PRD_INQIRE_H](`
	`[USR_NO] [int] NOT NULL,`
	`[PRD_INQIRE_DTM] [datetime] NOT NULL,`
	`[PRD_CD] [varchar](30) NOT NULL,`
	`[CRTR_ID] [varchar](20) NOT NULL,`
	`[CREAT_DTM] [datetime] NOT NULL,`
	`[UPUSR_ID] [varchar](20) NOT NULL,`
	`[UPDDE_DTM] [datetime] NOT NULL,`
 `CONSTRAINT [MST_USR_PRD_INQIRE_H_PK] PRIMARY KEY CLUSTERED `
`(`
	`[USR_NO] ASC,`
	`[PRD_INQIRE_DTM] ASC,`
	`[PRD_CD] ASC`
`)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]`
`) ON [PRIMARY]`
`GO`

`ALTER TABLE [dbo].[MST_USR_PRD_INQIRE_H] ADD  DEFAULT ('ADMIN') FOR [CRTR_ID]`
`GO`

`ALTER TABLE [dbo].[MST_USR_PRD_INQIRE_H] ADD  DEFAULT (getdate()) FOR [CREAT_DTM]`
`GO`

`ALTER TABLE [dbo].[MST_USR_PRD_INQIRE_H] ADD  DEFAULT ('ADMIN') FOR [UPUSR_ID]`
`GO`

`ALTER TABLE [dbo].[MST_USR_PRD_INQIRE_H] ADD  DEFAULT (getdate()) FOR [UPDDE_DTM]`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'사용자번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'USR_NO'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'상품조회일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'PRD_INQIRE_DTM'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'상품코드' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'PRD_CD'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'CRTR_ID'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'CREAT_DTM'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'UPUSR_ID'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H', @level2type=N'COLUMN',@level2name=N'UPDDE_DTM'`
`GO`

`EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'사용자제품조회이력' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'MST_USR_PRD_INQIRE_H'`
`GO`

```


<샘플데이터 생성 프로시저>
```
CREATE OR ALTER PROCEDURE PROC_MST_USR_PRD_INQIRE_H_INS 
   @P_CNT INT
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE @i INT = 1;
    DECLARE @V_PRD_INQIRE_DTM DATETIME;
    DECLARE @V_PRD_CD VARCHAR(30);

    WHILE @i <= @P_CNT
    BEGIN
        -- 랜덤 시간: 현재 시간으로부터 -0~10일 사이
        SET @V_PRD_INQIRE_DTM = DATEADD(DAY, -ABS(CHECKSUM(NEWID())) % 10, GETDATE());

        -- 랜덤 상품 코드: PRD00001 ~ PRD99999
        SET @V_PRD_CD = 'PRD' + RIGHT('00000' + CAST(ABS(CHECKSUM(NEWID())) % 99999 + 1 AS VARCHAR), 5);

        INSERT INTO [db_mst].[dbo].[MST_USR_PRD_INQIRE_H] 
		　　　( USR_NO
		　　　, PRD_INQIRE_DTM
		　　　, PRD_CD
		　　　)
        VALUES 
		　　　( @i
		　　　, @V_PRD_INQIRE_DTM
		　　　, @V_PRD_CD
		　　　);

        SET @i += 1;
    END
END;
```

<샘플 데이터 생성 프로시저 실행>
```
--　10만건=1분　31초 걸림.  1만건 = 9초
EXEC DBO.PROC_MST_USR_PRD_INQIRE_H_INS 10000;
```

<사용자테이블의 일련번호를 가져와 사용자번호 업데이트하기/>
```
UPDATE H
   SET H.USR_NO = U.USR_NO
  FROM DBO.MST_USR_PRD_INQIRE_H H  JOIN  (SELECT ROW_NUMBER() OVER (ORDER BY USR_NO) ROW_NUM, USR_NO　FROM [dbo].[MST_USER]) U ON H.USR_NO = U.ROW_NUM
  ;

```


