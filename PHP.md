- Mockeryでモックのメソッドに特定の引数が指定された時の挙動を定義する
  - `$mock->shouldReceive('methodName')->with(1)->andReturn('returnValue');`
  - https://readouble.com/mockery/1.0/ja/argument_validation.html

- php.iniの場所
  - `phpinfo()` で見る
  - `php —ini` で見る

- composerのタイムアウトを一時的に延ばす
  - `COMPOSER_PROCESS_TIMEOUT=2000 composer install`
  - https://www.ninton.co.jp/archives/6314

- response header X-powered-byを消す
  - php.iniに `expose_php=Off` を追加
