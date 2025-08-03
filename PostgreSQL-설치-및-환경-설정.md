### PostgreSQL 설치하기

- 실습 환경 시스템 update && upgrade

```sql
sudo apt update
sudo apt -y upgrade
```

## postgresql 설치

```sql
sudo apt install postgresql postgresql-client
```

### PostgreSQL DB 환경 구축

- postgres os 사용자로 로그인한 뒤 /etc/postgresql/12/main 디렉토리로 이동.

```sql
sudo su - postgres
cd /etc/postgresql/12/main
```

- postgresql.conf 의 listen_addresses 설정을 ‘*’ 으로, Debezium에서 replication 적용하기 위해 wal_level = logical 으로 변경.

```sql
- vi postgresql.conf
listen_addresses = '*'

wal_level = logical
```

- pg_hba.conf의 아래 IPV4의 address를 0.0.0.0/0 으로 변경

```sql
- vi pg_hba.conf
# "local" is for Unix domain socket connections only
local   all             all                                     md5

# IPv4 local connections:
host    all             all             0.0.0.0/0            md5
```

- postgresql 재 기동.

```sql
sudo systemctl restart postgresql
```

- psql 접속

```sql
sudo su - postgres
psql
```

- 새로운 user connect_dev 생성.

```sql
create user connect_dev password '1111';

alter user connect_dev createdb;

grant all privileges on database postgres to connect_dev;
```

- 새로운 user인 connect_dev로 postgres DB 접속

```sql
psql -h localhost -U connect_dev -d postgres
```

- psqll 접속 후 접속 DB 확인 및 신규 스키마 op_sink 생성.

```sql
\conninfo
\l
create schema ops_sink;
\dn
```

- default schema를 op_sink로 설정.

```sql
show search_path;
set search_path=ops_sink;
show search_path;
```

- op_sink 스키마에 테스트용 테이블 생성.

```sql
show search_path;

drop table if exists customers_sink;
drop table if exists products_sink;
drop table if exists orders_sink;
drop table if exists order_items_sink;
drop table if exists boards_sink;

-- 아래 Create Table 스크립트수행.
CREATE TABLE customers_sink (
customer_id int NOT NULL PRIMARY KEY,
email_address varchar(255) NOT NULL,
full_name varchar(255) NOT NULL
);

CREATE TABLE products_sink (
	product_id int NOT NULL PRIMARY KEY,
	product_name varchar(100) NULL,
	product_category varchar(200) NULL,
	unit_price decimal(10,0) NULL
);

CREATE TABLE orders_sink (
	order_id int NOT NULL PRIMARY KEY,
	order_datetime timestamptz NOT NULL,
	customer_id int NOT NULL,
	order_status varchar(10) NOT NULL,
	store_id int NOT NULL
);

CREATE TABLE order_items_sink (
	order_id int NOT NULL,
	line_item_id int NOT NULL,
	product_id int NOT NULL,
	unit_price decimal(10, 2) NOT NULL,
	quantity int NOT NULL,
	primary key (order_id, line_item_id)
);

CREATE TABLE boards_sink (
  board_id int NOT NULL PRIMARY KEY,
  subject_name varchar(100) NOT NULL,
  customer_id int NOT NULL,
  write_date date NOT NULL,
  write_datetime timestamp NOT NULL,
  content text
);

select * from customers_sink;
select * from products_sink;
select * from orders_sink;
select * from order_items_sink;
select * from boards_sink;

```