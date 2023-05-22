<!-- # ようこそNNSB Devへ  
ここでは、基本的な開発手順をまとめています。  
道中わからないことがあれば、気軽に質問してください。  
納得できるまで質問してくださいね？  
納得は全てに優先されます。  

## 必要なもの
* [MCコマンド](https://minecraftjapan.miraheze.org/wiki/コマンド)
* テキストエディタ [VSCode](https://azure.microsoft.com/ja-jp/products/visual-studio-code/) OR [Vim](https://forest.watch.impress.co.jp/library/software/vim/)
* [git](https://git-scm.com/downloads)
* [githubアカウント](https://github.co.jp)

## 事前準備の手順
1. 各種インストールを実行する。特にgitは忘れないように
1. githubにアクセスし、アカウントを作成する(すでにあれば)
1. インストールしたテキストエディタにプラグインを入れて使いやすいようにしよう。（任意だが入れたほうがとっても良い）

## 開発の手順
1. レポジトリをクローンする。  
   クローンとは、みんなの作業スペース(github上のソースコード類)を自分の環境に複製すること  
   $ `git clone https://github.com/kirigami-0/NNSB_main_system.git`  

1. 自分のデータを github 上のデータに反映する。  
   $ `git pull origin main_1`

1. 自身のブランチを作成する。(以下指定がなければテキストエディタで作業する。)  
   ブランチとは、複製したみんなの作業スペース(レポジトリ)に自分の作業スペースを作ること。  
     [ブランチ名命名規則](https://)にしたがってブランチを作成しましょう。  
   $ `git branch "ブランチ名"`

1. 自分のブランチで作業する。
   1. 作業して一段落したら自分の作業を確認して見ましょう。  
   $ `git status`  

   1. 自分が変更したものがないか確認してください。  
      変更したのファイル名を確認したい場合は以下のコマンドを使用してください。  
      $ `git diff --name-only`  

   1. 変更を確認したら、以下のコメントでステージングしましょう。  
      ステージとは、変更したソースを以下に記載するコミットできる場所へ移動させること。  
      以下のコマンドでステージを実行します。  
      $ `git add ファイル名`  

   1. ステージしたファイルをコミットしましょう。  
      コミットとは、追加や変更したファイルをGitに登録すること。  
      $ `git commit -m "内容"`  

      コミット内容が間違った場合、以下のコマンドを実行することで修正できます。  
      $ `git commit --amend "修正内容"`  

      ちゃんとコミットできたか、以下のコマンドを使用して確認してみましょう。  
      $ `git log`  

   1. コミットした内容をpushしましょう。  
      プッシュとは、コミットした内容をgithub上のレポジトリにアップロードすること。  
      $ `git push origin 自分の作業ブランチ名`  
      これで自分のブランチが、github上に追加されます。  

   1. プルリクエストを作成しましよう。  
      github 上で code から Pull requests をクリックする。
      Create Pull request ボタンをクリックする。  
      左のブランチ名を main_1 に 右のブランチ名を自分のブランチ名に設定する。   
      異常がなければ、以下のルールに従ってプルリク内容を書き込んでください。  
      [プルリクの内容テンプレート](https://)  

   > ここから下の作業は、承認者(MCコマンド上級者)の承認があるまで実行しないでください。 
   ### 承認者から指摘が来た場合  
     1. ソースコードを修正しましょう。  
     1. 変更差分を確認し add でステージングを行いましょう。  
     1. コミットを行いましょう。  
     1. プッシュをして、承認者に修正したことを伝えましょう。  

   ### 承認された場合  
     1. github 上で Pull requwsts タブからプルリクエストを選択する。  
     1. Create a merge commit を選んでマージボタンを押す。
   
***

## 承認者のやること
   1. 自分のタスクをやる
      開発者の流れに従ってゴリゴリ書いていってください。

   1. プルリク対応
      ソースを読み、承認か指摘を行ってください。  
      また、その旨をDiscordで通知してください。  

***

> 2022/10/10作成 -->
# NNSB wiki
ここでは、プレイヤー、開発者の両方の情報が入っています。 
  
プレイヤー目線では、主に利用規約やワールドの基本的な情報を記載しています。  
開発者目線では、主に環境構築手順や、仕様書、二次創作向けの情報を記載しています。

# 目次  
<details>
  <summary>
    プレイヤー向け情報
  </summary>

  - [利用規約](https://github.com/kirigami-0/NNSB_main_system/wiki/利用規約)
  - [世界観](./NNSB/)
  - [強化作業台](./NNSB/)
  - [ディメンション](./NNSB/)
  - [ジョブ](./NNSB/)
  - [属性](./NNSB/)
  - [難易度](./NNSB/)
  <!-- - [難易度](./NNSB/) -->
</details>
<details>
  <summary>
    開発者・二次創作書向け情報
  </summary>

  - [環境構築手順](https://github.com/kirigami-0/NNSB_main_system/wiki/環境構築)
  - [開発手順](https://github.com/kirigami-0/NNSB_main_system/wiki/開発手順)
  - [Git資料](https://github.com/kirigami-0/NNSB_main_system/wiki/gitに関する資料)
  - [各種命名規則](https://github.com/kirigami-0/NNSB_main_system/wiki/命名規則)
</details>