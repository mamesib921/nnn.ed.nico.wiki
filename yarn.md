yarn（ヤーン）は、Node.js のためのパッケージマネージャです。
すでにパッケージマネージャーとして、 Ubuntu 向けの apt コマンドを利用してきました。

yarn は、どのようなライブラリのパッケージがインストールされているのかを記録し、新しいパッケージのインストールや削除を簡単に行えるようにするプログラムです。

環境変数は、特別なシェル変数です。通常のシェル変数は現在実行しているシェルからしか参照できませんが、環境変数はシェルで実行したプロセスからも参照できます。 Ubuntu では、デフォルトでユーザー名が代入されている USER や、ユーザーのホームディレクトリの場所が代入されている HOME などがあります。もちろん自分で定義することもできます。

Ubuntu で、現在のシェルで定義されている環境変数一覧を見るには printenv コマンドを使います。


`curl -o- -L https://yarnpkg.com/install.sh | bash -s -- --version 1.21.1`


`export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"`

`source ~/.bashrc`

`yarn --help`


yarn による npm パッケージのインストールには、

グローバルインストール
ローカルインストール
以上の 2 つがあります。

グローバルインストールは、 Node.js の実行環境自体に npm パッケージをインストールします。
グローバルインストールをすることで、 ls や cd などと同様に、コマンドの形でどのディレクトリからでも実行できるようになる npm パッケージもあります。JavaScript で書かれたツールのインストールをする場合などに使います。

`https://github.com/progedu/yarn-training`


では、早速 yarn でパッケージをインストールしてみましょう。
HTTP リクエストを簡単に送ることができるライブラリ、 axios をローカルインストールします。

`yarn add axios`

`yarn add パッケージ名 --no-bin-links`

