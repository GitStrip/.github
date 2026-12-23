<img src="banner.png" alt="GitStrip：プロジェクトを開く前に、自動的に実行されるコードを見つけて取り除きます。" width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · 日本語 · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**偽の採用面接マルウェアから身を守ります。** GitStrip は無料のオープンソース Mac アプリです。リクルーターから届いたコーディングテスト、持ち帰り課題、リポジトリに、自動的にコードを実行するもの（git フック、コマンドを実行する git 設定、VS Code タスク、npm install スクリプト、AI アシスタントの設定、隠されたコード）がないか確認し、プロジェクトを開く前にそれらを取り除きます。

[**Mac 版をダウンロード**](https://github.com/GitStrip/gitstrip/releases/latest) · [Web サイト](https://gitstrip.github.io/ja/) · [詐欺の手口](https://gitstrip.github.io/ja/fake-job-interview-scam/) · [すでに実行してしまったら](https://gitstrip.github.io/ja/if-you-ran-it/)

### なぜ作られたのか

「リクルーター」が高給のリモート職を紹介し、短いコーディングテストを送ってきます。テストは zip、非公開リポジトリ、リンクのいずれかで届き、それを開く、`npm install` を実行する、別のブランチに切り替える、といったことを求められます。その中には、SSH 鍵、パスワード、ブラウザのセッション、暗号資産ウォレットを盗むコードが隠されています。GitStrip はそのコードをプレーンテキストで表示し、決して実行せず、クリーンなコピーを作成します。

### ここにあるもの

- [**gitstrip**](https://github.com/GitStrip/gitstrip)：Mac アプリ、`gitstrip-scan` コマンドライン版スキャナ（macOS と Linux）、CI 用の GitHub Action、VS Code と JetBrains の IDE 用の拡張機能
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap)：`brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io)：Web サイト

新しい手口を見つけましたか？ [報告してください](https://github.com/GitStrip/gitstrip/issues/new/choose)：報告された手口はそれぞれルールとテストケースになります。

District5 Ltd が開発。MIT ライセンス。
