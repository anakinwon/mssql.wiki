# [Pk순번을 일련번호로 Update하기]

## <MS-SQL 버전>
```
with tmp_table as (
    select customer_id, ROW_NUMBER() OVER(ORDER BY customer_id) as RN
      from dbo.test_table
)
update tmp_table
   set customer_id = RN;
```


## <ORACLE버전>
```
UPDATE TEMP_USER 
   SET SEQ = ROWNUM;
```

