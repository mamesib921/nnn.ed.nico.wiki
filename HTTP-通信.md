`nc nnn.ed.jp 80`

`GET / HTTP/1.1`

DNS とは、Domain Name System の頭文字を取ったものです。 ホスト名を IP アドレスに変換するシステムです。
なお、このホスト名のことを、ドメイン と呼ぶこともあります。

HTTPS とは、HTTP を SSL や TLS という方式で暗号化して通信を行うプロトコルです。
認証局による証明書を利用して暗号化を行うことで、通信経路上の盗聴や第三者によるなりすましを防止するために用いられます。
Web サイトなどで流出してはいけないパスワード情報や、個人情報をやりとりするページでは HTTPS で通信する必要があります。
デフォルトのポートは、443 番が利用されています。

`%USERPROFILE%\vagrant\ubuntu64_18\workspace\httpd`

 tmux を起動して Ctrl + b → c でウィンドウを作成し 1 番ウィンドウ

`cd ~/workspace/httpd`

`python3 -m http.server 8000`

このコマンドは、Ubuntu に標準でインストールされている Python （パイソン）というプログラミング言語の機能を使い、http のサーバーをカレントディレクトリ . のファイルを使って 8000 番ポートで立ち上げるという意味になります。

これでサーバーが立ち上がったので、今度はウィンドウ 0 番をクライアントにして、サーバーにアクセスしてみます。
Ctrl + b → 0 でウィンドウ 0 番へ切り替えてから、

curl http://localhost:8000/index.html

ポートフォワード

`%USERPROFILE%\vagrant\ubuntu64_18\Vagrantfile`

line aad 27 `config.vm.network "forwarded_port", guest: 8000, host: 8000`

この設定は仮想化された Ubuntu のポートへの通信を、実際に使っている Windows や Mac のポートに転送する設定で、 ポートフォワードと呼ばれています。

`cd ~/workspace/httpd`

`python3 -m http.server 8000`

管理者として起動した PowerShell へ、以下を入力します。

`cd ~\vagrant\ubuntu64_18`

`vagrant reload --provision`

` ps -fA | grep python`