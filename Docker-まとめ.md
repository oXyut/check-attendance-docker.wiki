# 一般にDockerとは
Dockerとは、Linaxのコンテナ技術により仮想環境を作成し、それを配布、実行するためのプラットフォームである。Dockerを使うにあたって、いくつかの用語を負ぶえる必要がある
## Dockerコンテナ
Dockerコンテナとは、Dockerによって構築される仮想環境のことである。DockerコンテナはホストOSを共有しているため軽快な動作が可能であり、またコンテナ間は独立しているため互いに干渉しない。
## Dockerイメージ

## Dockerファイル

## Dockerレジストリ

# このプロジェクトにおけるDocker
今回のプロジェクトではVSCode で2つのDockerコンテナを構築している。

## Dockerコンテナの構築
VSCodeは、プロジェクトルートにある Dockerfile を使用してDockerコンテナを構築する。今回はgit@github.com:oXyut/check-attendance-dockerからクローンしたディレクトリ(check-attendance-docker)にあるDockerfile を使用する。
コンテナが構築され、起動すると、VS Codeはそのコンテナ内でプロジェクトまたはフォルダを開く。これにより、ローカルマシンの設定や依存関係に影響されることなく、一貫した開発環境で作業できる。

## next_appコンテナ
Next.jsベースのWebアプリケーションを実行するためのコンテナである。2つの異なるDocker Composeファイルと2つの異なるDockerfileを使用して構成されており、開発環境と本番環境の両方に対応している。

## dbコンテナ
dbコンテナは、PostgreSQLデータベースを実行するためのコンテナである。開発環境で使用される。

## 開発環境と本番環境
開発環境と本番環境でコンテナの構築に利用する使用するDocker compose とDocker fileが異なる。
### 開発環境
Docker compose とDocker fileはdocker-compose.dev.ymlとDockerfile.devを使用する。
コマンド'docker-compose -f docker-compose.dev.yml up --build'を実行することでコンテナが構築される。
### 本番環境
Docker compose とDocker fileはdocker-compose.ymlとDockerfileを使用する。
コマンド'docker-compose up --build'を実行することでコンテナが構築される。

## check-attendance-docker について
このディレクトリにあるDockerコンテナの構築に関するファイルはつぎの4つである

### docker-compose.dev.yml
next_app、dbという2つのコンテナを定義し、実行するための設定をしている。
NODE_ENV=developmentという環境変数が設定されており、開発環境の設定に特化している。
### docker-compose.yml
next_appコンテナを実行するための設定が書かれている。
ビルドに使用するDockerfileが`Dockerfile`であると定義しており、本番環境の設定をしている。
### Dockerfile
next_appのためのDockerイメージを構築するためのDockerfileである。本番用実行コマンド: CMD ["node", "server.js"]を使用して、本番用のサーバーを起動している。
### Dockerfile.dev
next_appのためのDockerイメージを構築するための設定をしている。アプリケーションの依存関係をインストールし、開発環境をセットアップしている。
