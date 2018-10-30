Welcome to the whole_issue wiki!    

# Tips
## bundle installしてもサーバが立ち上がらない時
```bash
$ sudo apt-get install libpq-dev  
$ gem install pg -v '0.18.4' --source 'https://rubygems.org/'
$ bundle install
$ rails s
```

で解決しました。
***

## 全ユーザーへの通知作成方法

1. lib/tasks/message.txt を作成し、本文を書く
2. `rails runner lib/tasks/notice_sender.rb` を実行する
***

## 本番環境でレイアウト崩れが起きた場合

開発環境で発生しなかったレイアウト崩れが、本番環境において発生した。

解決策
`RAILS_ENV=production bundle exec rake assets:precompile`
を忘れていた。

cssが反映しないっぽい。
***
## リリースノートの作り方

### バージョンの命名則
`${VERSION} = ver-${MAJOR}.${MINOR}.${PATCH}`
${MAJOR} = 0
${MINOR} = 1
${PATCH} = (日付４桁)

例) `ver-0.9.1023`

### リリースノート作成方法
1. ターミナル上で
  `git tag -a ${VERSION} -m "第 n スプリント" <commit id>` （n はスプリントの番号）
  `git push origin ${VERSION}`

2. github 上で
   **releases** にアクセス
![release](https://user-images.githubusercontent.com/19949534/47339830-61af6f00-d6d7-11e8-8f5f-0fafb3d29b89.png)
  

  先頭に今 push した tag があるのでクリック（ここでは `tmp` としている）
![example_tag](https://user-images.githubusercontent.com/19949534/47340072-1e093500-d6d8-11e8-8f06-457bf59fde86.png)


  右上の Edit Tag をクリック
![edit_tag](https://user-images.githubusercontent.com/19949534/47340142-50b32d80-d6d8-11e8-97d3-f01cc94b3d7a.png)


  Release title は何も書かずに
  Describe this tag にリリースの内容を書く
  prerelease にチェックを入れて Submit
![edit_page](https://user-images.githubusercontent.com/19949534/47340266-a25bb800-d6d8-11e8-8c93-8e7bf2c420ce.png)
***

## Branch の命名則
さすがに `dev/*` と `develop/*` が混在するのはいただけないので・・・

ぼく個人としての分け方はこんな感じでした。

***
* `master`:
  メインブランチ。常にリリース可能な状態であることが望ましい。
  なので基本的に他のブランチからの pull request を受けるだけ。

* `develop/*`:
  `master` から生やす*統合ブランチ* 。普段の開発は主に`develop` から生やした 
`feature/*` ブランチを使う。
基本消さない。  (つまり `master` と `develop` は常に生きてる状態)

* `feature/*`:
  `develop` から生やす*トピックブランチ* 。
  今までの使い方でいくと、`develop` を更に細切れにしたイメージ。
  `develop/*` に統合される。

* `fix/*` or `hotfix/*`:
  バグ修正用ブランチ。緊急時に`master` から切られるのが `hotfix`。
  俺はこれと別に `develop/*` から切る `fix/*` みたいな使い分けをしてる。
  特に意味があるわけじゃないけど。

* `release/*`:
  リリース準備用のブランチ。\* にはバージョン名を書くのがいいかもしれない
***

**\* の部分にはそのブランチの作業内容がわかるような名前をつける**
ハイフン区切りが気に入ってるんだけどどうでしょうか。

例）`develop/add-image-preview`

参考文献：
[ブランチの運用](https://backlog.com/ja/git-tutorial/stepup/stepup1_2.html)
[トピックブランチと統合ブランチでの運用例](https://backlog.com/ja/git-tutorial/stepup/stepup1_5.html)

### その他
ブランチは原則、生えてきたところに統合する
pull request で間違いやすいから注意してね

***