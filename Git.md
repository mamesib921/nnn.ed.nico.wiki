`sudo apt update`

`sudo apt install git`

SSH の公開鍵と秘密鍵の作成

ssh-keygen

Generating public/private rsa key pair.
Enter file in which to save the key (/home/vagrant/.ssh/id_rsa):
作成するファイル名を尋ねられていますが、デフォルトでよいので、そのまま Enter を押します。

Enter passphrase (empty for no passphrase):
この鍵を利用するためのパスワードを入力して、 Enter を押します。

Enter same passphrase again:
パスワードの確認です。

The key fingerprint is:
The key's randomart image is:

入力がうまくいけば、上記のように表示され、フィンガープリントという鍵を簡略化したものと 鍵を表すアスキーアートで表現された画像情報が表示されます。

ls ~/.ssh

authorized_keys  id_rsa  id_rsa.pub

cat  ~/.ssh/id_rsa.pub


GitHub

Settings 
「 SSH and GPG keys 」
あなたの Linux ログインユーザー名（ubuntu や vagrant など）と、マシン名（ubuntu-bionic や vagrant など）を組み合わせて、わかりやすい名前をつけましょう。

git clone git@github.com:自分のGitHubアカウント名/assessment.git

リポジトリとなっているディレクトリ内で以下のコマンドを実行することで、最新の変更を受け取ることができます。

git pull origin gh-pages


git config --global user.email ここに自分のアドレス
git config --global user.name ここに自分の名前

git commit -m ""

git push origin master


git init

git commit -m ""

git remote add origin git@github.com:******

git push -u origin master

git checkout develop

git push git@github.com:mamesib921/node_vform.git

git log git@github.com:mamesib921/node_vform.git
