以下のいずれかのコマンドでプロセスIDを検索
ps -fA | grep python
lsof -i :5000 | grep python
kill processID