## CLI

- install
```SHell
sudo apt install git git-gui -y
```

- switch repository
  - https://qiita.com/minoringo/items/917e325892733e0d606e
```Shell
git remote -v
git remote set-url origin newurl
```

git config credential.helper store

- git cloneで
```Shell
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/...
```
- になる
  - パスワード入力時にgithubのパスワードではなくアクセストークンを入力(MFA設定時のみ？)
  - icon→settings→Developer settings→Personal access tokens
  - アクセストークンは作った後で見ることができないので、作った直後にメモしておく必要がある。

- remote branchをcheckout
```Shell
git branch -a
git checkout -b other_branch origin/other_branch
```
  - https://www.setoya-blog.com/entry/2012/11/04/132746

- httpsでclone
  - tokenをgenerateしてそれをgit cloneのpasswordに入力
    - https://qiita.com/tq_jappy/items/6e2f81f372e4abaa5139

- git pull -> fetch and merge 
  - https://qiita.com/ota42y/items/e082d64f3f8b424e9b7d

- gitのユーザーが変わってclone, pullなどでUnauthorizeになった時は、.git-credentialsを削除してpullとかし直す(windows only)

- 直前のコミットコメント修正
  - `git commit —amend`
  - https://docs.github.com/ja/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/changing-a-commit-message
  - 2つ前以前になるとrebaseが必要になるそう
    - https://web-engineer-wiki.com/git/commit-message-fix/

### etc
```
# 消されたremote branchをlocalでも削除
git fetch --prune
# force pushされたのを取り込む
git reset --hard origin/xxx
# show current branch
git branch --contains
```

## GUI
- 起動時にスペルチェック機能が使えないエラー
  - 編集→オプション→スペルチェック辞書をnoneにする

## Github
- markdownのcheckbox
  - `[x]`

- コメントの装飾
  - https://qiita.com/ucan-lab/items/eeef46cee4b928106d1d
  - `> [!NOTE]`
  - `![ask](https://img.shields.io/badge/review-ask-9b71ae.svg)`
  - などなど
  - saved replyに登録しておくと便利
    - https://github.com/settings/replies
    - コメント欄の右上の矢印アイコンから呼び出せる
