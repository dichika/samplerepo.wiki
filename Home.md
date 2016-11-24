チュートリアル資料

## 初回のみの作業
まず最初にローカル（自分のPC）に、連携したいリモートのレポジトリ（今回はNDB-tkyのレポジトリ）をクローンする。
```
git clone 「対象レポジトリのClone or downloadを押すと表示されるアドレス」
```

例えば以下のようなコードになる。

```
git clone git@github.com:dichika/samplerepo.git
```

## 通常の更新作業
git add で更新したファイルをgitに知らせる。
git commit で知らせたファイルをgitにコミット（登録）する。-m はオプションであり、その後に続く文字列をコミットの際のメッセージとする。
git push でローカル（自分のPC）のgitと連携しているリモートのレポジトリ（今回はNDB-tkyのレポジトリ）のmasterブランチにコミットを送信する。

```
git add sample.sql
git commit -m "クエリを1行追加"
git push origin master
```

![](http://kray.jp/wp/wp-content/uploads/2013/08/git_why02.png)

いきなりコミットするのではなく、git add とgit commitの二段階に分ける理由は下記ページに詳しい。

実作業を考えると一段階挟んだ方が効率が良いということ。

http://kray.jp/blog/git-why-explanation/#commit-add
