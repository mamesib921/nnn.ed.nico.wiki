Node.js をインストールするために、 nvm という、 Node.js のバージョンを管理するツールを導入します。

では nvm をインストールするため、 以下のコマンドを実行してください。

`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash`

次に、本来起動時に読み込まれる .bashrc を、今すぐ読み込むためのコマンドを実行します。

`source ~/.bashrc`

`nvm`

と打ち込んで、

nvm を使って Node.js をインストール

nvm install v10.14.2
nvm use v10.14.2

`node --version`


`node`

REPL (レプル) とは Read-Eval-Print Loop（リード・イーバル・プリント・ループ）の略称で、入力したコードをその場で実行して、結果を表示するツールです。
以前に Chrome のデベロッパツールの Console で JavaScript を試した環境と同じようなもので

REPL は、 Ctrl + c を二度押すことで終了できます。


`mkdir workspace/my-first-node-js`

`cd workspace/my-first-node-js`

`touch app.js`

`'use strict';`

`const number = process.argv[2] || 0;`

`let sum = 0;`

`for (let i = 1; i <= number; i++) {`

  `sum = sum + i;`

`}`

`console.log(sum);`