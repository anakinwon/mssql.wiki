<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anaki/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
.font5
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
.font6
	{color:black;
	font-size:11.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
.font7
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
.font8
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl67
	{text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl68
	{vertical-align:top;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl69
	{color:windowtext;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl70
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl71
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl72
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#E2EFDA;
	mso-pattern:black none;}
.xl73
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl74
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl75
	{vertical-align:top;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl76
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl77
	{vertical-align:top;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl78
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl79
	{font-size:10.0pt;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl80
	{text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl81
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl82
	{border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


NO | MSSQL 항목 | 점검 방법(인터뷰리스트   참고)
-- | -- | --
1 | 기본 계정의 패스워드, 정책 등을   변경하여 사용 | [sa 계정의 패스워드 설정 여부 확인]     1) Select name, password from sys.syslogins where name='sa'          2) SA계정 패스워드 복잡도 설정 여부     [답변예시]     sa 계정의 패스워드를 특수문자 / 영문대소문자 / 숫자를 3가지 조합으로 8자리 이상 사용
2 | 데이터베이스의 불필요 계정을   제거하거나, 잠금설정 후 사용 | [계정 확인]     1) SELECT TOP (@cnt) @name= NAME FROM SYS.SYSLOGINS ORDER BY NAME          2) 계정별 사용 용도 및 목적
3 | 패스워드의 사용기간 및 복잡도를 기관   정책에 맞도록 설정 | [암호 정책 및 설정 현황]     1) SELECT Name, is_expiration_checked, is_disabled, IS_POLICY_CHECKED from   sys.sql_logins where type='S';          2) 계정관리 솔루션 등에서 패스워드 규칙 설정
4 | 데이터베이스 관리자 권한을 꼭 필요한   계정 및 그룹에 허용 | [ 관리자 권한 소유 계정]     1) SELECT cast(SP2.[name] as varchar(30)) AS 'ServerRole', cast(SP1.[name]   as varchar(30)) AS 'ID' FROM sys.server_principals SP1 JOIN   sys.server_role_members SRM ON SP1.principal_id = SRM.member_principal_id   JOIN sys.server_principals SP2 ON SRM.role_principal_id = SP2.principal_id   where SP2.[name]='sysadmin' ORDER BY SP1.[name], SP2.[name]     화면 캡쳐          2) 계정별 관리자 권한 소유 사유
6 | DB 사용자 계정의 개별적 부여 및   사용 | [DB 접근제어 솔루션 사용시]     DB 접근제어 솔루션 계정 발급 현황          [DB 접근제어 솔루션 미사용시]     1) SELECT S.LOGINAME, S.LOGIN_TIME FROM sys.sysprocesses S,   sys.dm_exec_connections C WHERE S.spid = C.SESSION_ID          2) DB계정 발급 현황(공유계정 사용여부)
7 | 원격에서 DB서버로의 접속 제한 | [DB 접근제어 현황]          [예시답변]     방화벽(혹은 DB 접근제어,  DB 계정 관리 솔루션 등)에서   IP를 기반으로 접근제어 적용
8 | DBA   이외의 인가되지 않은 사용자가 시스템 테이블에 접근할 수 없도록 설정 | [일반 계정 중 시스템 테이블 접근 가능 현황]     1) SELECT cast(su.name as varchar(30)) AS Principal, cast(ao.name as   varchar(20)) AS Object, cast(p.permission_name as varchar(20)) AS Permission   from sys.database_permissions p, sys.database_principals dp, sys.all_objects   ao, sys.sysusers su where ao.object_id=p.major_id and   p.grantee_principal_id=dp.principal_id and p.grantee_principal_id=su.uid and   dp.name='public' and dp.name='guest' and ao.type='S';          2) 1)에서 결과값 출력 시 사유
11 | 일정 횟수의 로그인 실패 시 이에 대한   잠금정책이 설정 | [DB   접근제어 솔루션 사용시]     패스워드 재사용 관련 설정 현황          [MSSQL 설정 확인 방법]     MSSQL 접속 > [계정] > [로그인 속성] > [일반] > 암호 정책 강제 적용 및 암호 만료 강제 적용   확인     화면캡처
15 | 응용프로그램   또는 DBA 계정의 Role이 Public으로 설정되지 않도록 조정 | 1) SELECT user_name(p.grantee_principal_id) 'User', o.name   'Object',p.permission_name      FROM sys.objects o, sys.database_permissions p     WHERE o.object_id=p.major_id AND p.grantee_principal_id in(0,2)
18 | 인가되지   않은 Object Owner의 제한 | [Public Role 부여 테이블]     1) SELECT DISTINCT O.type_desc      FROM SYS.DATABASE_PRINCIPALS U JOIN SYS.DATABASE_PERMISSIONS P ON   U.PRINCIPAL_ID=P.GRANTEE_PRINCIPAL_ID      JOIN SYS.ALL_OBJECTS O ON P.MAJOR_ID=O.OBJECT_ID      WHERE P.STATE_DESC <> 'DENY' AND U.NAME IN ('GUEST','PUBLIC')     화면캡처          2) 1)출력 시 테이블 별 Public Role 부여 사유
19 | 인가되지   않은 grant option 사용 제한 | 1) select cast(object_name(id) as varchar(30)) as object,   cast(user_name(uid) as varchar(20)) as grantee, cast(user_name(grantor) as   varchar(20)) as 'Granted by' from sysprotects where protecttype = 204 begin   select cast(object_name(id) as varchar(30)) as objectname,   cast(user_name(uid) as varchar(20)) as userid, cast(user_name(grantor) as   varchar(20)) as 'Granted by', case action when 193 then 'SELECT' when 195   then 'INSERT' when 196 then 'DELETE' when 197 then 'UPDATE' when 198 then   'CREATE TABLE' when 203 then 'CREATE DATABASE' when 207 then 'CREATE VIEW'   when 222 then 'CREATE PROCEDURE' when 224 then 'EXECUTE' when 228 then   'BACKUP DATABASE' when 233 then 'CREATE DEFAULT' when 235 then 'BACKUP RULE'   when 236 then 'CREATE LOG' when 26 then 'REFERENCES' when 178 then 'CREATE   FUNCTION' end as Permmision from sysprotects where protecttype = 204; end
21 | 데이터베이스에 대해 최신 보안패치와   벤더 권고사항을 모두 적용 | [버전확인]     1) SELECT SERVERPROPERTY('productversion') as Version,   SERVERPROPERTY('productlevel') as 'Service Pack'          2) 최근 데이터베이스 보안패치 날자 및 현황
23 | 보안에   취약하지 않은 버전의 데이터베이스를 사용하고 있는가? | [버전확인]     1) SELECT SERVERPROPERTY('productversion') as Version,   SERVERPROPERTY('productlevel') as 'Service Pack'     화면캡처
  |   |  



</body>

</html>
