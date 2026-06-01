- convert request body(ArrayList) to String
```
%dw 2.0
output text/plain
—
write(payload, “application/json”)
```

- convert JSON String to ArrayList
  - `output applicaftion/java`

- munitでattributesをいじりたい場合はmunit:attributesを使う
- Entra IDからのtoken取得はmsal4jにまかせられる
- Microsoft Fabricのtableの読み込み
  - db:selectでいける
  - configはdb:generic-connectionを使い、接続文字列にサービスプリンシパルの情報(user, pass)を設定する必要がある
- 書き込みはJDBC経由でできないので、Azure Data Lake Storage Connectorを使ってファイルを送信し、Fabric側でテーブルにデータを投入してもらう、でいいはず
- ファイルの送信はの下記の3段階でやるっぽい
  - azure-data-lake-storage:create-or-rename
  - azure-data-lake-storage:update-path action=”append”
  - azure-data-lake-storage:update-path action=”flush”
- APIKitというものを使うとAPIのroutingを勝手に作ってくれる
  - flow名をget:\pathのように書く
- JSONの配列から特定の1項目を取り出してそれを配列にする
```
%dw 2.0
output application/json
—
payload map (item, index) -> item.hoge
```

- get content length
```
%dw 2.0
import * from dw::util::Coercions
output application/json
—
sizeOf(toBinary(vars.content, “UTF-8”))
```

- 現在日時の1月前の日時を取得する
```
<set-variable value=”#[(now() - |P1M| as String { format: ‘yyyy-MM-dd HH:mm:ss’ }]” variableName=”hoge” />
```
