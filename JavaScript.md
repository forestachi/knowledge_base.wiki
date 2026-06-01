- location.reloadには引数はない？
  - https://developer.mozilla.org/ja/docs/Web/API/Location/reload では引数について言及されていない
  - https://developer.mozilla.org/ja/docs/Web/API/Location では何故か引数について言及されている
  - https://html.spec.whatwg.org/multipage/history.html#dom-location-reload や https://html.spec.whatwg.org/multipage/history.html#dom-location-reload には引数について記述されていない

- \uxxxxの展開
  - `JSON.parse(‘{“hoge”: “\u3035”}’)`
  - `console.log(“\u30d5”)`
- string to \uxxxx
  - `encodeURI(“hogehoge”)`

# jest
- vscodeでjest実行
  - Jest Runnerをインストールする

- ファイル指定
  - `npx jest tests/unit/components/Xxx.spec.ts`
  - `npx vue-cli-service test:unit tests/unit/components/Xxx.spec.ts`

# jwt
- jwt -> payload
  - `atob("token".split(".")[1].replace(/-/g, '+').replace(/_/g, '/'))`
