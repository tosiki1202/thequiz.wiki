## Welcome to the "thequiz" wiki!
Githubはチーム開発で広く用いられるバージョン管理ツールです
各々がカチャカチャ開発してもファイルの破綻や競合を防いでくれたり、レビューやプルリクを通じてプロジェクトの進行度と理解を共有したりできます

***

## 開発環境・バージョン情報
* Unity Editorのバージョン: 2021.3.23f1 (揃えないとGUIDの参照というのがぶっこわれてunityプロジェクトが動かなくなるらしいです) 
* シーンのアスペクト比： 960:540 
* FontsフォルダーとChatGPTConnection.csはgitで管理してないので、各々LINEでファイルを受け取り追加してください。

***

## Githubを用いた開発フロー
### 1. Issueを投げる
 UIやオンライン機能、画面デザインなど大きなものから、例えばGPT生成文の格納エラー時の挙動を改善したり選択肢押下時にタイマーを表示させたりなど、細かな機能改善のものまで多くの開発事項があると思います。<br>
 Issue投げなくてもPull Requestsのときに開発は共有されますが、まずはこのような開発内容の提案または相談をtosiki1202のリポートリポジトリのIssuesに投げてチームで共有したほうがいいかもしれません

### 2. 自分のリモートリポジトリを最新状態に更新する
tosiki1202/thequizをForkした自分自身のリモートリポジトリがそれぞれあると思います。そして、自分のローカル環境にはGitBashがインストールされており、みなさん`git clone git@github.com ...` でファイルを複製されたのではないかと思います。<br>
Gitで`git remote -v`を実行してみてください。おそらくこんな出力が返ってくると思います。<br>
```
origin	git@github.com:(自分のユーザ名)/thequiz.git (fetch)
origin git@github.com:(自分のユーザ名)/thequiz.git (push)
```
この状態ではGitとtosiki1202のリモートリポジトリが繋がってないため、最新状態の更新がめんどくさいです。<br>
`git remote add upstream git@github.com:tosiki1202/thequiz.git`を実行して、upstreamという名前でtosiki1202のリモートリポジトリにアクセスできるように設定します。<br>
再度`git remote -v`を実行して、リモートリポジトリにupstreamが追加されていることを確認してください。<br>
```
origin	git@github.com:kawahata-r/thequiz.git (fetch)
origin	git@github.com:kawahata-r/thequiz.git (push)
upstream git@github.com:tosiki1202/thequiz.git (fetch)
upstream git@github.com:tosiki1202/thequiz.git (push)
```
この状態で`git pull upstream main`というコマンドを実行すると、upstreamリポジトリのmainブランチの内容を引っ張ってきて、自分のローカルブランチと比較・変更をすることができます。上書きではないです。強制的に上書きを行うコマンドもあるらしいので必要な場合は調べてみてください<br>
そうして更新したローカルブランチの内容は`git push origin (自分のリモートリポジトリのブランチ名)`を実行して、Githubに送り付けられます。<br>
コンフリクトが発生してどうしてもpullやpushがどうしてもダメな場合は、自分の開発進捗は失われますが、リポジトリを消してしまってForkからやり直してもいいと思います。<br>
または、`git reset --hard upstream/main`を実行することでここのmainブランチの状態に自分のローカルブランチを回復することができます。GUIDや.meta関連の面倒なエラーが出たら恐らくこれが応急処置手段になります(11/2現在)

### 3. ローカルに新しいbranchを作成する
`git branch example-branch`<br>
`git checkout example-branch`<br>
と続けて実行するか、簡単に
`git checkout -b example-branch`と入力することで、新しいブランチを作成し作業ブランチを切り替えることができます

### 4. ソースファイルの編集・追加を行い、ローカルブランチにadd,commitする
標準コードエディターの設定はされましたでしょうか。VS CodeやVisual Studioをgitのconfigに設定すると、Bashからパスを指定してエディターを開くことで出来て便利です。もちろんvimやemacsを習熟しているのならそれでも結構です。Unityのproject窓からエディターを開けば、十分かもしれませんが

### 5. 自分のリモートリポジトリにローカルブランチをpushする
自分のリモートリポジトリは、特に変更していないのなら"origin"という名前が当てられています。`git push origin example-branch`は、originリポジトリのexample-branchを探してきて、あれば更新、なければ新規作成してリモートリポジトリを更新するコマンドです。pushはこまめにするのがおすすめです。<br>
また、tosiki1202のリモートリポジトリに自分のローカルブランチをpushすることもできます。作業場所が変わるだけであまり意味はないかもしれません

### 6. 自分のリモートリポジトリからtosiki1202のリモートリポジトリ宛てのpull requestを作成する
tosiki1202のメインブランチは硬めのルールで守られており、pushで変更することができなかったりpull requestを進行するのにレビューが必要であったりなど危ない変更は通らないようになっているので、ガンガンプルリクを飛ばしても構いません。プルリク作成時に入力できる文章は箇条書きなど要約的に変更内容を綴ってください。

### 7. 他の人のレビューを待つ
tosiki1202のmainブランチを変更する場合のみ、レビューが必須となっています。レビューの結果修正が必要だとされたら4.に戻って自分のリモートリポジトリを更新する必要があります。

### 8. レビューで承認がもらえたら、mergeに進む。
mergeは誰でもできますが、プルリク作成者か、レビューをつけた人がやるのがいいかもしれません。

### 9. mergeが終わったら使い終わったbranchをリモート・ローカル共々削除する
自分のリモートリポジトリと、ローカルリポジトリ両方にマージされたbranchが浮く状態になるので、それを削除して新しいbranchを作成し開発サイクルを回します。

# 更新履歴
11/2
* git resetコマンドに関する記述を追記
* レイアウト変えた

10/31
* ページを作成