# 講師用｜1人で4人分を予行演習する

確認するのは、AとBだけが競合し、CとDはそのまま取り込めることです。[参加者用の手順書](HANDSON.md)を別のタブで開きます。**本番の `trip-a` 〜 `trip-d` は使いません。**

## 1　練習場所を選ぶ

- **PCだけで練習する場合**　リポジトリの外に新しい空フォルダーを作り、初期版の [trip.md](trip.md) と [memo.md](memo.md) をコピーします。VS Codeでそのフォルダーを開き、Gitの名前とメールを確認して次を実行します。発行やPR作成は省きます。

```sh
git init -b main
git add trip.md memo.md
git commit -m "遠足のしおりの初期版"
```

- **GitHubの画面も練習する場合**　教材PRがマージされた後に[実習用リポジトリ](https://github.com/sf-ko-shimada-sudo/github-for-everyone)を別のフォルダーにクローンします。練習のコミットやPRも公開されます。自分のPRは自分で承認できないため、承認が必須なら別の人に依頼するか、PCだけで練習します。

どちらも左下が `main`、変更一覧が空、しおりが **9:00・正門・水筒** であることを確認します。次の出力を控えます。1行目の結果は開始時点の版を識別するIDです。

```sh
git rev-parse main
git show main:trip.md
```

## 2　全員分の枝を先に作る

```mermaid
flowchart TD
    M["main（初期版を維持）"] --> R["rehearsal（練習の共通版）"]
    R --> A["rehearsal-a"]
    R --> B["rehearsal-b"]
    R --> C["rehearsal-c"]
    R --> D["rehearsal-d"]
```

VS Code左下の `main` →「新しいブランチの作成（Create new branch）」で `rehearsal` を作ります。GitHubを使う場合は「ブランチの発行（Publish Branch）」を押します。**rehearsal から main へのPRは作りません。**

左下から `rehearsal` を選んで新しい枝を1本作り、また `rehearsal` に戻る操作を4回繰り返します。PCだけの練習では、次の4行でも同じ位置に枝を作れます。

```sh
git branch rehearsal-a rehearsal
git branch rehearsal-b rehearsal
git branch rehearsal-c rehearsal
git branch rehearsal-d rehearsal
```

## 3　4人分の提案を作る

左下で表の枝を順に選び、毎回9:00・正門・水筒から始まることを確かめます。しおりの担当行と、memo.md の「未確認」を「確認済み」に、「Aさん」を自分の名前に変えます。空行を保って保存し、trip.md だけをステージしてコミットします。

各枝で次の2行を実行します。1行目の結果が `trip.md` だけ、2行目が ` M memo.md` だけなら成功です。GitHubではPRの「Files changed」も1件か確認します。**次の枝へ移る前に**メモの「確認済み」を「未確認」に、名前を「Aさん」に戻し、保存して変更一覧が空になることを確認します。

```sh
git diff --name-only rehearsal...HEAD
git status --short
```

| 選ぶ枝（compare） | 変更 | GitHubでの取り込み先（base） |
|---|---|---|
| rehearsal-a | 9:00 → 8:30 | rehearsal |
| rehearsal-b | 9:00 → 9:30 | rehearsal |
| rehearsal-c | 正門 → 体育館前 | rehearsal |
| rehearsal-d | 水筒 → 水筒、雨具 | rehearsal |

GitHubを使う場合は各コミット後に発行し、「Pull requests」→「New pull request」で **base を rehearsal に変更してから** compare を選びます。タイトルの先頭に「練習」を付けます。4件作ったら各PR上部の取り込み先を再確認します。誤って main 宛てにしたら、マージせず「Edit」で base を変更し、差分を見直します。

## 4　選んだ方法で取り込む

### GitHubで練習する場合

1. Aをマージし、BのPRを再読み込みします。競合が出たら「Resolve conflicts」で時刻の2案と区切りを `- 集合時刻　8:45` の1行に置き換えます。
2. 「Mark as resolved」→「Commit merge」。BのPRの差分が8:30から8:45になったことを確認してマージします。ローカルで解消する場合は参加者手順の `trip-b` を `rehearsal-b`、`origin/main` を `origin/rehearsal` に読み替えます。
3. C、Dの順に競合なしでマージできるか確認します。VS Code左下で **rehearsal** に戻り、「ソース管理」→「…」→「プル（Pull）」を押します。

### PCだけで練習する場合

変更一覧が空の状態で、Aを取り込み、Bの枝に練習の共通版を取り込みます。

```sh
git switch rehearsal
git merge --ff-only rehearsal-a
git switch rehearsal-b
git merge rehearsal
```

ここで `CONFLICT` が出れば狙いどおりです。エクスプローラーで `trip.md` を開き、[参加者用の手順書](HANDSON.md)のとおり競合部分だけを8:45の1行に直して保存します。

```sh
git add trip.md
git commit -m "集合を8:45に決定"
git switch rehearsal
git merge --ff-only rehearsal-b
git merge --no-edit rehearsal-c
git merge --no-edit rehearsal-d
```

## 5　合格条件と再実施

```sh
git show rehearsal:trip.md
git rev-parse main
git show main:trip.md
```

- 練習版は **8:45・体育館前・水筒、雨具** で、時刻は1行だけです。
- 手元の main のIDが開始時と一致し、内容は **9:00・正門・水筒** です。GitHubを使った場合はブラウザーでも「Code」→「main」で初期版と最新コミットを確認します。
- 再実施時はPCだけなら新しい空フォルダーを使います。GitHubなら初期版の main から `rehearsal-02` を作り、枝名も `rehearsal-02-a` 〜 `rehearsal-02-d`、全PRのbaseも `rehearsal-02` に変えます。過去の枝を削除する必要はありません。

## 当日の開始前

4人の招待承諾と書き込み権限、mainの初期版と空行を確認します。40分の時点で4件のPRがそろったらレビューを開始します。Aのマージ後にBの画面を全員で見て、競合が解消されてからC、Dに進みます。
