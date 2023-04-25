## リポジトリをチェックアウトする

WAICのaria-practicesリポジトリをチェックアウトする

```bash
git clone git@github.com:waic/aria-practices.git
```

[本家のリポジトリ](https://github.com/w3c/aria-practices)をリモート`w3c`として登録する。

```bash
git remote add w3c git@github.com:w3c/aria-practices.git
```

以上で、`origin`がWAICのリポジトリ、`w3c`が本家のリポジトリとしてチェックアウトされます。

## WAICリポジトリを本家に追随する

WAICリポジトリを最新の本家のコミットまで追随するには次の手順をなぞってください。

作業は`main`ブランチで実行します。

```bash
git checkout main
```

`main`ブランチを`w3c`から最新化

```bash
git pull w3c
```

`origin` = WAICのリポジトリにpush

```bash
git push origin
```

## 現在公開中のAPGのバージョンを特定する

[w3c/wai-aria-practicesリポジトリのpublicationブランチ](https://github.com/w3c/wai-aria-practices/tree/publication)から参照されている[aria-practicesリポジトリのバージョン](https://github.com/w3c/wai-aria-practices/tree/publication/_external)を確認する。
