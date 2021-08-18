- PK変更
  - https://qiita.com/growsic/items/59447a4f0515738cc868
```
alter table hoge_table add column range_hour int(4) first;
alter table hoge_table drop primary key, add primary key(range_hour, topic_code, updated_at);
```

# etc
```
alter table table_name add column culumn_name data_type(digits) first;
alter table table_name drop primary key, add primary key(column_name);
alter table table_name rename to new_table_name;
```
