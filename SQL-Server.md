# SQL Server
- テーブル定義を調べる
```
exec sp_columns @table_name = 'table_name', @table_owner ='dbo'
```

- TEXT列にSQL文でデータを投入できない？

- down castしないと演算結果がおかしくなることがある
```
cast(id as smallint) + 1000
```

- dockerのsqlcmdを使う
```Shell
docker-compose exec db /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "password" -Q "query"
```

- pk名を調べるクエリ
```SQL
SELECT name  
FROM sys.key_constraints  
WHERE type = 'PK' AND OBJECT_NAME(parent_object_id) = N'table_name';  
```
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/delete-primary-keys?view=sql-server-2017

- add primary key
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/create-primary-keys?view=sql-server-2017
```SQL
ALTER TABLE table_name
  ADD CONSTRAINT PK_name PRIMARY KEY CLUSTERED (column_name);
```
  - 単一→複数の時はdropしてから追加でいいと思う
    - https://qiita.com/ousiu0730/items/e046253cb8a386ee605f

- auto increment
```SQL
create table table_name (
col_name int identity(a, b) # aから始まりbずつ増える 
)
```

- テーブルの制約
```SQL
sp_help user_information
```

- 列追加
```SQL
alter table table_name add column_name nvarchar(2) null;
```
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/add-columns-to-a-table-database-engine?view=sql-server-2017

- 列名変更
```SQL
exec sp_rename 'table_name.column_name', 'new_column_name', 'COLUMN';
```
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/rename-columns-database-engine?view=sql-server-2017

- drop primary key
```SQL
alter table table_name drop constraint primary_key_name
```
  - https://sql-oracle.com/sqlserver/?p=414
  - 制約名がわからないと消せない
    - http://stdman.blogspot.com/2009/07/sql-server.html
  - drop tableした方が早そう

# エラー関連
- delete文がコケる
```SQL
DELETE failed because the following SET options have incorrect settings: 'QUOTED_IDENTIFIER'. Verify that SET options are correct for use with indexed views and/or indexes on computed columns and/or filtered indexes and/or query notifications and/or XML data type methods and/or spatial index operations.
```
エラーメッセージ中の変数？の設定をoffにすると通るっぽい
```
SET QUOTED_IDENTIFIER OFF
```
