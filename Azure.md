# Azure Functions
- azure functionsのlogはplatform features -> log streamingで見ると良さげ？
  - function個別のlog streamingと同じで何も出ない時がある。なぞ

- functionsとB2C連携について
  - https://qiita.com/TsuyoshiUshio@github/items/8e6c604fa698e39de959

- functionのログを後で見たい→insightっていうのを有効にしないといけない？
  - https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-monitoring

- azure functionの戻りのstatus code 0
  - function appのCORSの設定で許可するホストを追加する(platform featuresのCORS)

- azure function apps deployでerror
  - Deploymentsからログを見ると
    - Central Directory corrupt

- proxyのせい？
  - https://github.com/Microsoft/vscode-azureappservice/issues/867
  - よくわからないが、function appを消して新規appとしてdeployしたらdeployはできた

- function app deploy時に謎warning
```
/home/ubuntu/.nuget/packages/microsoft.azure.webjobs.script.extensionsmetadatagenerator/1.1.0/build/Microsoft.Azure.WebJobs.Script.ExtensionsMetadataGenerator.targets(33,5): warning : Error processing /home/ubuntu/xxx/FunctionApps/bin/Release/netcoreapp2.1/publish/bin/Cosmos.CRTCompat.dll for extension metadata: BadImageFormatException Bad IL format.Error processing /home/ubuntu/xxx/FunctionApps/bin/Release/netcoreapp2.1/publish/bin/Microsoft.Azure.Documents.ServiceInterop.dll for extension metadata: BadImageFormatException Bad IL format. [/home/ubuntu/xxx/FunctionApps/functions.csproj]
```

- azure functionsのapplication settingをダウンロードする話
  - https://qiita.com/TsuyoshiUshio@github/items/190437a7099ded9ce731

- azure functionsで環境変数の読み書き
```C#
        public static IConfigurationRoot CONFIG = new ConfigurationBuilder()
            .AddJsonFile("local.settings.json", true)
            .AddEnvironmentVariables()
            .Build();

        public static string API_KEY_VALUE = CONFIG["FACE_API_KEY"];
```
- 設定
  - azure portal -> function apps -> Configuration -> Application Settings -> New Application Setting

- app serviceのkuduに接続しようとするとAuthorizedなんちゃらっていうエラーメッセージが表示される
  - cookieを消してログインしなおしたら直った。エラーになった原因は不明。タイムアウトとかそういう類のもの？

- C#からBlob Storageにアクセス
  - https://tomosoft.jp/design/?p=7026
    - コードを書いてみると所々エラーになってだめぽ
  - https://docs.microsoft.com/ja-jp/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=linux
    - これベースのコードを書いたらできた

- azure functionsでBlob Storageの任意のpathにファイルを出力する
  - Runの引数のRouteを”aaa/{hoge}”(functionNameと違う名前/パラメータ)とかにして
  - [Blob(“dir/{hoge}/{DateTime}_{rand_guid}”), FileAccess.Write] Stream outStream とかにする
  - hostname/api/aaa/hogeでアクセス
  - できたfunctionとできないfunctionがある(できない方は404)
  - キャッシュの問題なのか？同じfunction appに2つ同じような設定があるとダメなのか？
  - よくわからないのでbindを使わずに書くことにした

- azure functionsからblob storageを参照したい時
  - function appの設定で
  - platform feature -> configuration -> Application Setting -> New Application Setting
  - nameは適当、valueはstorage accountのaccess key
  - そこで設定したnameをfunctionのBlobのConnectionに書くとBlob Storageと繋がるらしい

- blob storageのファイル更新をトリガーにするのは良くないらしい
  - queue storage経由でトリガーを発泡してfunctionを実行するのが良いらしい
    - https://tech-lab.sios.jp/archives/7505#Blob_Trigger

- azure functions v2でprojファイルに依存関係を書いて使うみたい

- azure functionsではSystem.Drawing.Commonを使えなかった
  - https://stackoverflow.com/questions/51904125/azure-function-gives-error-system-drawing-is-not-supported-on-this-platform

- azure functions log
  - https://qiita.com/papettoTV/items/5b0c530af9a35dd32d8d
    - UIが変わっててこのサイトの通りのオペレーションができず
    - 違うところ(platform features)にlog streamのリンクがあった
    - 関数のページを開いて下の方のlogsでもlog streamが見れた
    - insightを有効にしていれば(?)monitorで過去の実行結果が見られる

- azure function v1 to v2
  - https://blog.shibayan.jp/entry/20181113/1542088011

- vscodeでC#を使ってazure functionsを作る
  - .NET core 2.1
  - .NET core CLI(dotnet-sdk 2.2)

- vscode extension
  - C#(for Visual Studio Code)
  - Azure Functions

- C# on azure functionでjsonを返す
  - https://ameblo.jp/weta/entry-12349446339.html

- .NET core CLI
  - https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial/install

- Azure Functions Core Tools
  - https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-run-local
 
- Visual Studio Code を使用した初めての関数の作成
  - https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-create-first-function-vs-code

- azure functionsのIPアドレスについて
  - https://docs.microsoft.com/ja-jp/azure/azure-functions/ip-addresses

- azure functions 2.0
  - .NET core 2.1
  - install to ubuntu 16.04
    - https://dotnet.microsoft.com/download/linux-package-manager/ubuntu16-04/sdk-2.1.604

- localhostでTimer Triggerのfunctionを起動
  - `curl "http://localhost:7072/admin/functions/functionName" -X POST -d '{}' -H "Content-Type: application/json"`

- KQL
  - https://ascii.jp/elem/000/004/040/4040588/

## CLI
- Function Appの環境変数設定

```
az login
az account set --subscription xxx
az functionapp config appsettings list --name xxx --resource-group xxx --query "[? contains(name,'xxx')]" --output table
az functionapp config appsettings set --name xxx --resource-group xxx --settings "xxx=xxx" --query "[? contains(name,'xxx')]" --output table

# setのパラメータにもqueryを指定した方がset後の出力がスッキリする
az functionapp config appsettings set --name xxx --resource-group xxx --settings "xxx=xxx" --query "[? contains(name,'xxx')]" --output table
```

- azure monitor
  - `az monitor app-insights query --apps xxx --analytics-query "requests | project timestamp, id, operation_Name, invocationId=customDimensions['InvocationId'] | take 20" --output jsonc`
  - appsに渡す値はapplication insightsのapi accessのところに書いてある
  - 初回実行時にextensionをインストールするように言われる
    - `The command requires the extension application-insights. Do you want to install it now? The command will continue to run after the extension is installed. (Y/n): `

# Blob Storage
- BlobStorageのファイル名やコンテナ名は大文字NG
  - https://docs.microsoft.com/ja-jp/azure/architecture/best-practices/naming-conventions

- static web site on blob storage
  - need storage v2
    - https://qiita.com/yotan/items/69ea9c005bb2bff32f45

- ブロック BLOB には、約 4.7 TB までのテキストとバイナリ データが格納されます。 ブロック BLOB は、個別に管理できるデータ ブロックで構成されます。
  - block blob == 1ファイルっていうイメージ？
    - https://docs.microsoft.com/ja-jp/azure/storage/blobs/storage-blobs-introduction

# Event Hub
- event hubからblob storageへデータを送るには、event hub captureというものを使って送るらしい
- event hub captureのoutputはavro
  - https://docs.microsoft.com/ja-jp/azure/event-hubs/event-hubs-capture-overview

- EventHubにメッセージ？を送るサンプルの作り方(C#)
  - https://docs.microsoft.com/ja-jp/azure/event-hubs/event-hubs-dotnet-standard-getstarted-send

- Azure Event Hubにデータを送る為に必要(C#)
  - https://www.nuget.org/packages/Microsoft.Azure.EventHubs/


# Face API
- Face APIで503エラー
  - {"error":{"code":"Unspecified","message":"Internal server error"}}
  - Content-typeの内容が不正だったのが原因
    - x application/json; charset=utf8
    - o application/json; charset=utf-8

- face apiのpitchは下向いてるとマイナスになる

- Face API
  - add faceで複数の顔が写った画像を使って顔登録する時はtargetFaceを指定しないといけない
  - targetFaceは顔を囲む矩形
    - https://westus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f3039523b

- 2つの顔比較 -> verify
  - https://[location].api.cognitive.microsoft.com/face/v1.0/verify
  - 引数
    - faceId1, faceId2

- 顔検知 -> detect
  - 戻り値のfaceIdは時限

- ユーザー情報、写真取得
  - persongroup→person→persistedFaceというツリー構造
  - 画像を取得する手段があるかどうか今のところ不明

- 本人確認
  - 画像をアップロードして顔検知(detect)→その顔が登録済みユーザーのものと一致しているか識別(identify)
  - ※identifyを実行する際にpersongroupを指定する為、1persongroupに全ユーザーを登録しないといけない？

- 学習
  - persongroup単位で学習させる(train)

- 写真登録
  - persongroup作成(/persongroups)→person作成(persons)→personに写真追加(persistedFaces)
  - ※persongroupIdは任意の値を指定して登録可能。personId, persistedFaceId等は自動で振られる。
  - ※画像はjpeg, png, gif形式で6MBまで
    - JPEG, PNG, GIF (the first frame), and BMP format are supported. The allowed image file size is from 1KB to 6MB.

- face api
  - person group
    - S0-tier subscription quota: 1,000,000 person groups. Each holds up to 10,000 persons.
    - グループ1m個作れて、1グループ辺りmax10k人ってこと？

  - large person group
    - A large person group is a container holding the uploaded person data, including the face recognition features. It can hold up to 1,000,000 entities. 
      - 1グループに1mエンティティ収納可能らしいけど、エンティティって何？人？写真？

  - LargePersonGroup と LargeFaceList は、まとめて大規模操作と呼びます。 LargePersonGroup には、最大 100 万人、その 1 人あたり最大 248 個の顔を保持できます。 LargeFaceList には、最大 100 万人の顔を保持できます。 大規模操作は、従来の PersonGroup と FaceList に似ていますが、新しいアーキテクチャなのでいくつかの違いがあります。
    - https://docs.microsoft.com/ja-jp/azure/cognitive-services/face/face-api-how-to-topics/how-to-use-large-scale

- Face API
  - reference
    - https://westus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395250
    - 今の最新版ではマスク判定もできる
  - Japan East - japaneast.api.cognitive.microsoft.com
    - create persongroup(PUT)
      - https://[location].api.cognitive.microsoft.com/face/v1.0/persongroups/{personGroupId}

  - FaceList add face(POST)
    - https://[location].api.cognitive.microsoft.com/face/v1.0/facelists/{faceListId}/persistedFaces[?userData][&targetFace]

    - JPEG, PNG, GIF (the first frame), and BMP format are supported. The allowed image file size is from 1KB to 6MB.

    - GETもある
      - https://[location].api.cognitive.microsoft.com/face/v1.0/facelists/{faceListId}[?returnRecognitionModel]

    - request headers
      - Ocp-Apim-Subscription-Key

# Key Vault
- Key VaultのsaecretをCLIで追加
  - `az keyvault secret set --name hoge --vault-name hogehoge --value MyVault`

# Stream Analytics
- Stream AnalyticsのoutputにAzure Functionsを指定できるらしい
  - めんどくさい変換とかもできそう

- 一度に非常に多数の BLOB をアップロードすると、まれなケースですが、Stream Analytics がいくつかの BLOB の読み取りをスキップすることがあります。 
  - https://docs.microsoft.com/ja-jp/azure/stream-analytics/stream-analytics-define-inputs
  - blob storageのイベントはevent gridを使ってハンドルするのが良い？

- Stream Analyticsのinputはevent hub, blob storage, IoT hub
  - 形式はcsv, json, avro
    - https://docs.microsoft.com/ja-jp/azure/stream-analytics/stream-analytics-add-inputs

- Stream AnalyticsのoutputはSQL Database, event hub, blob storage, cosmos DB, functionsなど
  - 形式はcsv, json, avro
    - https://docs.microsoft.com/ja-jp/azure/stream-analytics/stream-analytics-define-outputs

# etc
- azureのMFAについて
  - https://docs.microsoft.com/ja-jp/azure/active-directory-b2c/active-directory-b2c-reference-mfa
  - firebaseの匿名ユーザーのようなものは無さそう

- azure cliインストール
  - https://docs.microsoft.com/ja-jp/cli/azure/install-azure-cli-apt?view=azure-cli-latest

- cosmosDB client for .net core
  - sudo dotnet add package Microsoft.Azure.DocumentDB.Core --version 2.5.1
    - https://www.nuget.org/packages/Microsoft.Azure.DocumentDB.Core/

- azure ocr
  - https://japaneast.api.cognitive.microsoft.com/vision/v2.0/ocr?language=ja
  - https://westus.dev.cognitive.microsoft.com/docs/services/5adf991815e1060e6355ad44/operations/56f91f2e778daf14a499e1fc

- The Microsoft.EventGrid resource provider is not registered in subscription...
  - https://docs.microsoft.com/ja-jp/azure/azure-resource-manager/resource-manager-register-provider-errors
  - ここに書いてあるstorage account側からevent登録？をしたらできたっぽいけどよくわからん
    - https://docs.microsoft.com/ja-jp/azure/event-grid/blob-event-quickstart-portal

- event grid
  - サーバーレスでイベントをハンドルして別のサービスにdispatchしてくれるサービス？
  - inputはevent hub, blob storageなど
  - outputはfunctions, event hub, queue storageなど
    - https://azure.microsoft.com/ja-jp/services/event-grid/

- azure virtual machineのserial consoleはブート診断を有効にしないと使えない
  - https://docs.microsoft.com/ja-jp/azure/virtual-machines/troubleshooting/boot-diagnostics

- kudu
  - https://xxx.scm.azurewebsites.net/
