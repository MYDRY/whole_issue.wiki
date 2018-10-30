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

## 全ユーザーへの通知作成方法

1. lib/tasks/message.txt を作成し、本文を書く
2. `rails runner lib/tasks/notice_sender.rb` を実行する
