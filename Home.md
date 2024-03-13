Welcome to the kmisskey wiki!

# ブランチまとめ

- main: ZonePane開発用のメインブランチ
- upstream_master: https://github.com/uakihir0/kmisskey に同期するブランチ
- add_registry_methods: i/registry 関連のメソッドを追加するブランチ。Object(Any)の対策が必要なので保留。


# 作業メモ

## 上流と同期する(upstream_masterブランチ)
```
$ git fetch upstream main
$ git switch upstream_master
$ git merge upstream/master
$ git push
```

## 上流にrebaseする(mainブランチ)
```
$ git switch main
$ git rebase upstream/master
```


## PRを送る

- PR用ブランチを作る
```
$ git switch -c pr_nullable
```

- PRしたいコミットだけを抽出する
```
$ git rebase -i upstream/master
```

- PR用ブランチをpushする
```
$ git push --set-upstream origin pr_nullable
```

- PRを作成する

