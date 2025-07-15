# Azure

- install JDK

```Shell
# openjdkとか色々削除
sudo apt purge openjdk-8-jdk
sudo apt purge openjdk-8-jdk-headless
sudo apt purge openjdk-8-jre

- JDKやJava関連のツールのインストールを楽にできるSDKMAN!を使う
sudo curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version

- ref https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-reference-java
# 「Azure Functions ランタイムは、Java SE 8 LTS (zulu8.31.0.2-jre8.0.181-win_x64) をサポートします。」
# 8系の最新バージョンをインストールする
# インストール可能なJDKのバージョンは「sdk list java」で確認できる
sdk install java 8.0.222-zulu
java -version

- gradle
sdk install gradle
gradle -version
```
- blob storageにアクセスするやり方
  - https://docs.microsoft.com/ja-jp/azure/storage/blobs/storage-quickstart-blobs-java
- function app作成にmavenが必要
  - sudo apt install maven

- Azure Functions Core Toolsで起動したTimer Trigger functionを手動起動する
```Shell
curl "http://localhost:7071/admin/functions/functionName" -X POST -d '{}' -H "Content-Type: application/json"
```

# checkstyle
- SuppressionCommentFilter
  - offCommentFormatのコメント～onCommentFormatのコメントの間の警告を無視する
 - https://checkstyle.sourceforge.io/config_filters.html#SuppressionCommentFilter

- SuppressWithNearbyCommentFilter
  - commentFormatのコメントが書いてある行の警告を無視する
  - https://checkstyle.sourceforge.io/config_filters.html#SuppressWithNearbyCommentFilter

# CSV
- orangesignalとsupercsvはどっちがいい？
  - http://orangesignal.github.io/orangesignal-csv/csv_library_feature_matrix.html

# doma2
- truncate
  - interfaceのdefault methodでクエリ手書きしてUpdateBuilder.execute
  - https://gitter.im/domaframework/doma

# gradle
- gradle with lombok
  - dependencyに「annotationProcessor 'org.projectlombok:lombok:x.xx.x'」を追加
  - https://jappy.hatenablog.com/entry/2018/05/31/213814

- gradleで実行可能jarを作る
  - shadow pluginを使う
    - https://qiita.com/suin/items/641c1c1ec9ab5447221e
  - gradle shadowJar
  - jarタスクにメインクラスがどれかを書く必要あり

- gradle init
  - https://qiita.com/pe-suke/items/0351b8bbc44b84f80504

```Shell
# write proxy settings
vi ~/.gradle/gradle.properites

cd projectDir
gradle init --type pom
```

# IntelliJ
- mvn testとIntelliJでall tests実行するのだと実行順序が違う模様

# jackson
- jacksonでenumのvalueをjsonに出力したい場合、(private fieldの)valueに@JsonValueを付与する。

```Java
import com.fasterxml.jackson.annotation.JsonValue;

public enum HogeEnum {
    HOGE("1"),
    FUGA("2"),
    PIYO("3");

    @JsonValue
    private String value;

    private HogeEnum(String value) {
        this.value = value;
    }
}
```

# JDK
- toLowerCase(Locale.ROOT)にした方が良い話
https://engineering.linecorp.com/ja/blog/tolowercase-pitfalls-and-case-folding/

# lombok
- lombok.SneakyThrows: RuntimeExceptionにして投げなおしてくれる

# maven
- mavenでlombokを使ってcompile
  - dependencyを書く
  - compiler pluginの設定を追記
    - https://stackoverflow.com/questions/35394885/lombok-not-compiling-in-maven

- pom.xmlに書いたdependencyのlibraryを落としてくる
  - mvn compileの時に落ちてくる？

- proxy setting of maven
  - sudo apt install mavenでインストールした場合、/usr/share/maven/conf/settings.xml
    - ref https://qiita.com/nikuyoshi/items/567f78e07e5733907491

- 個別にテスト＆デバッグ
  - `mvn -Dtest=MySuperClassTest -Dmaven.surefire.debug test`

- mvn test debug
  - `mvn test -Dmaven.surefire.debug="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5006"`

- mvn testのJUnit stacktraceを見る
  - `mvn test -DtrimStackTrace=false`

# RxJava
- Singleの結果を同期的に取得するにはblockingGet()を使う？

# vscode
- インストールするのはJava Extension Pack

# etc
- streamで二重ループ
  - flatMapを使う？
    - https://qiita.com/yamii/items/b6dcdf0b0d265e9e77ce
    - https://qiita.com/KevinFQ/items/97137efb2159009b60e1
    - https://teratail.com/questions/139965
- double array to byte array
  - https://stackoverflow.com/questions/16892580/convert-array-of-doubles-to-bytearray-in-java
- JavaからWindowsが管理している証明書を参照する
  `-Djavax.net.ssl.trustStoreType=Windows-ROOT`
  - https://stackoverflow.com/questions/41257366/import-windows-certificates-to-java
- Map.ofはKVがmax10個。11個以上の場合はMap.ofEntiriesを使うと良いらしい。

# other
Java固有の話じゃないので後で別のページに移動するかも

- < しか使わない派
https://qiita.com/kitoo/items/bec038105471eec82689

-
ヨーダ記法
https://qiita.com/Sirloin/items/d24e182ac405fbc8a280
