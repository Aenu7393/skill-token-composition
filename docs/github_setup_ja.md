# GitHubへの公開・更新手順

この資料はAenu7393/skill-token-composition向けです。公開用一式は同梱のrepositoryフォルダです。現時点ではローカル準備済みで、GitHubへの公開完了は確認していません。

## 最初の公開

1. GitHubへ自分のアカウントAenu7393でログインし、https://github.com/new を開きます。
2. OwnerをAenu7393、Repository nameをskill-token-compositionにします。Descriptionは次の文を使えます。

   Research in progress: robot motion representation, composition and reuse with continuous Skill Token activations.

3. 誰でも見られる研究紹介にする場合はPublicを選びます。Add READMEはオフ、.gitignoreとLicenseは未選択のままでCreate repositoryを押します。READMEと.gitignoreは準備済みのものを使います。すでに同名repoが存在する場合は上書きせず、別名にするか内容を確認してください。
4. 作成直後の画面でuploading an existing fileを選びます。READMEを作成済みならAdd file → Upload filesから進めます。
5. 公開用パッケージを展開し、repositoryフォルダの【中身】をすべてアップロードします。repositoryという外側のフォルダやZIPそのものはアップロードしません。README.mdがGitHubの一番上に来て、assets・docs・resultsも並ぶ構成です。
6. Commit changesの説明へInitial research overview and experiment snapshotと入力し、Commit changesを押します。
7. https://github.com/Aenu7393/skill-token-composition を開き、README、図、動画リンク、実験ページが表示されることを確認します。ログアウトしたブラウザでも開ければ一般公開されています。

## 公開後に設定するとよい項目

リポジトリ右側Aboutの歯車からWebsiteに https://daigo-skill-token-stacking.netlify.app/ を設定できます。Topicsはrobot-learning、imitation-learning、skill-learning、continual-learning、liberoなどが候補です。動画ページはシミュレータ上の動作であることをREADMEに明記しています。

## READMEを直す

GitHubでREADME.mdを開く → 鉛筆ボタン → 編集 → Previewで図と文章を確認 → Commit changes。新しい研究結果はdocs/experiments.mdと対応するresults/JSON・CSVを一緒に更新します。

## 今後コードを追加する

学習・評価コードは整理中としてあります。コード公開時には、必要なファイルと実行手順を同時に追加し、第三者実装のライセンス表記を確認します。生データ・checkpoint・資格情報・私的ログをアップロードしないよう、.gitignoreを用意しています。

## README構成の参考

- STAR：https://github.com/iLearn-Lab/ICML25-STAR
- QueST：https://github.com/pairlab/QueST
- GitHub公式手順：https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories

初回公開物は研究紹介・図・動画リンク・完了済み予備結果です。未実施の継続学習を実施済みにしたり、進行中の原稿を採択済み論文にしたりしない形で準備しています。
