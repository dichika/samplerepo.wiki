チュートリアル資料

```
git clone
```

## 通常の更新作業
git add で更新したファイルをgitに知らせる。
git commit で知らせたファイルをコミットする。-m はオプションであり、その後に続く文字列をコミットの際のメッセージとする。
git push でローカル（自分のPC）のgitと連携しているリモートのレポジトリ（今回はNDB-tky）
```
git add sample.sql
git commit -m "クエリを1行追加"
git push origin master
```
![](http://kray.jp/blog/git-why-explanation/attachment/git_why02/)