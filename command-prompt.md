- 任意のサイズのファイルを作る
  - `fsutil file createnew test.txt 1024`
- typeコマンドで標準入力の入力値をファイルに書き出す
  - `type CON > output.txt`
- port使ってるprocessを確認＆強制終了
  - `netstat -ano | find "xxxx"`
  - `taskkill /f /pid yyyy`
  - https://qiita.com/opengl-8080/items/38f42dbdc1aea7c2f229

## ffmpeg
- mp4 to mov
  - `ffmpeg -i "input.mp4" -c:v copy -c:a copy -f mov "output.mov”`
