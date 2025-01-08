# [Pk순번을 일련번호로 Update하기]

## <MS-SQL 버전>
```
WITH tmp_table AS (
    SELECT customer_id, ROW_NUMBER() OVER(ORDER BY customer_id) AS RN
      FROM dbo.test_table
)
UPDATE tmp_table
   SET customer_id = RN;
```


## <ORACLE버전>
```
UPDATE TEMP_USER 
   SET SEQ = ROWNUM;
```

