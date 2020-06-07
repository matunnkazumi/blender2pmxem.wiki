# 作業フロー

## 基本方針
Git-Flowです

https://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html

とは言え、GitHubのプルリクエストも使うので適宜アレンジ

## feature
1. 作業開始
    1. `git flow feature start MYFEATURE`
1. 目標まで作ったらpush
    1. `git flow feature publish`
1. マージはプルリクエストで行う。
    1. CIのテストは全部通すこと

## hotfix
1. 作業開始
    1. `git flow hotfix start VERSION`
1. 修正作業
    1. 目標の修正と動作確認
    1. bl_infoのversion番号更新
    1. CHANGELOG.mdの更新
1. プルリクエストを作って、CIだけ流す
    1. `glt flow hotfix publish VERSION`
    1. GitHubのコミット履歴にマークをつけさせる
    1. 通ったらプルリクエストはクローズ
1. マージ
    1. `git flow hotfix finish VERSION -p`
    1. マージはローカルで行う。-p オプションでpushもまとめて行う

### タグメッセージ
バージョン番号と同じ

### マージログ
修正概要。CHANGELOG.md の該当箇所のコピペで良さそう

## release
1. 作業開始
    1. `git flow release start RELEASE`
    1. bl_infoのversion番号更新
    1. CHANGELOG.mdの更新
1. プルリクエストを作って、CIだけ流す
    1. `git flow release publish RELEASE`
    1. CIが通ったらクローズ
1. マージ
    1. `git flow release finish RELEASE -p`
    1. 作ったタグでGitHubリリースを作成
    1. パッケージなんかはCIで自動生成しているのでしばし待つ

### タグメッセージ
バージョン番号と同じ

### マージログ
CHANGELOG.md の該当箇所で
