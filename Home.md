Welcome to the whole_issue wiki!
bundle installしてもサーバが立ち上がらない時

$ sudo apt-get install libpq-dev
↓
$ gem install pg -v '0.18.4' --source 'https://rubygems.org/'
↓
$ bundle install
↓
$ rails s

で解決しました。