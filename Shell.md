- チェックサム(git bash for Windows)
  - `certutil -hashfile test.csv SHA256`
  - `certutil -hashfile test.csv MD5`

- curlでファイルアップロード
  ` curl -i -X POST [http://localhost:8082/upload](http://localhost:8082/DUM123/upload) -F "hoge=hoge" -F "checksum=bebc34303b9f5846b3e9bb87de67c7da" -F
file=@./test.csv`
