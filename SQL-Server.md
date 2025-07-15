# SQL Server

## docker compose
- `docker-compose exec db /opt/mssql-tools/bin/sqlcmd -W -S localhost -U SA -P "password" -d "databasename"`
- `docker-compose exec db /opt/mssql-tools/bin/sqlcmd -W -S localhost -U SA -P "password" -d "databasename" -Q “query”`

## Query

### DDL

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

- 列追加
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/add-columns-to-a-table-database-engine?view=sql-server-2017
```SQL
alter table table_name add column_name nvarchar(2) null;
```

- 列名変更
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/rename-columns-database-engine?view=sql-server-2017
```SQL
exec sp_rename 'table_name.column_name', 'new_column_name', 'COLUMN';
```

- drop primary key
  - https://sql-oracle.com/sqlserver/?p=414
  - 制約名がわからないと消せない
    - http://stdman.blogspot.com/2009/07/sql-server.html
  - drop tableした方が早そう
```SQL
alter table table_name drop constraint primary_key_name
```

### etc
- テーブル定義を調べる
```
exec sp_columns @table_name = 'table_name', @table_owner ='dbo'
```

- TEXT列にSQL文でデータを投入できない？

- down castしないと演算結果がおかしくなることがある
```
cast(id as smallint) + 1000
```

- pk名を調べるクエリ
```SQL
SELECT name  
FROM sys.key_constraints  
WHERE type = 'PK' AND OBJECT_NAME(parent_object_id) = N'table_name';  
```
  - https://docs.microsoft.com/ja-jp/sql/relational-databases/tables/delete-primary-keys?view=sql-server-2017

- テーブルの制約
```SQL
sp_help user_information
```

- indexの確認
  - `select * from sys.indexes where object_id = (select object_id from sys.objects where name = 'table_name' and type = 'U');`

- uniqueの確認
  - `select * from sys.default_constraints where parent_object_id = (select object_id from sys.objects where type = 'U' and name = 'table_name');"`

- 外部キー情報確認
  `select fk.name, fkc.constraint_column_id, pt.name, pc.name, rt.name, rc.name from sys.foreign_keys fk join sys.foreign_key_columns fkc on fk.object_id = fkc.constraint_object_id join sys.tables pt on fkc.parent_object_id = pt.object_id join sys.columns pc on fkc.parent_object_id = pc.object_id and fkc.parent_column_id = pc.column_id join sys.tables rt on fkc.referenced_object_id = rt.object_id join sys.columns rc on fkc.referenced_object_id = rc.object_id and fkc.referenced_column_id = rc.column_id where pt.name = 'table_name_from';`

- indexの対象列の確認
  - `select si.object_id, si.name, si.index_id, sic.column_id, sc.name from sys.indexes si left outer join sys.index_columns sic on si.object_id = sic.object_id and si.index_id = sic.index_id left outer join sys.columns sc on si.object_id = sc.object_id and sic.column_id = sc.column_id where si.object_id = (select object_id from sys.objects where name = 'table_name') and si.name = 'index_name';`

- デフォルト制約確認
  - `select * from sys.default_constraints where parent_object_id = (select object_id from sys.objects where type = 'U' and name = 'table_name');`

- 実行計画の表示
  - 簡易的なもの
    - 'set showplan_text on;`
  - 詳しいもの
    - `set statistics profile on;`

- indexについて
  - 公式のわかりやすい資料は見つけられていない
  - clustered index scanは遅いらしい(Table Scanに近い？
    - https://www.slideshare.net/hamu502/sql-server-102391836
    - 末端のnodeに実データが入っているらしい？
      - https://learn.microsoft.com/ja-jp/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described?view=sql-server-ver16
      - https://qiita.com/fuk101/items/2e6a225a97a14f0f2850#%E3%82%A4%E3%83%B3%E3%83%87%E3%83%83%E3%82%AF%E3%82%B9%E3%81%AE%E7%A8%AE%E9%A1%9E

- 暗号化列の値をwhereに入れる時は変数を使う
  - `declare @hoge nvarchar(18) ='0399999999'`
  - `select * from table_name where phone_number = @hoge;`

#### エラー関連
- delete文がコケる
```SQL
DELETE failed because the following SET options have incorrect settings: 'QUOTED_IDENTIFIER'. Verify that SET options are correct for use with indexed views and/or indexes on computed columns and/or filtered indexes and/or query notifications and/or XML data type methods and/or spatial index operations.
```
エラーメッセージ中の変数？の設定をoffにすると通るっぽい
```
SET QUOTED_IDENTIFIER OFF
```

## sqlcmd
- -yで文字数指定しないと結果が途中で切れる
  - -yは-W(column width)と共存できない
- dockerのsqlcmdを実行
  - docker-compose exec db /opt/mssql-tools/bin/sqlcmd -W -S localhost -U SA -P "password" -d "database" -Q "query"
