# 一般にDockerとは
Dockerとは、Linaxのコンテナ技術により仮想環境を作成し、それを配布、実行するためのプラットフォームである。Dockerを使うにあたって、いくつかの用語を負ぶえる必要がある
## Dockerコンテナ
Dockerコンテナとは、Dockerによって構築される仮想環境のことである。DockerコンテナはホストOSを共有しているため軽快な動作が可能であり、またコンテナ間は独立しているため互いに干渉しない。
## Dockerイメージ

## Dockerファイル

## Dockerレジストリ

# このプロジェクトにおけるDockerとは
今回のプロジェクトではVSCode で2つのDockerコンテナを構築している。

## Dockerコンテナの構築
VSCodeは、プロジェクトルートにある Dockerfile を使用してDockerコンテナを構築する。今回はgit@github.com:oXyut/check-attendance-dockerからクローンしたディレクトリ(check-attendance-docker)にあるDockerfile を使用する。

## check-attendance-docker 
このディレクトリにあるDockerコンテナの構築に関するファイルの内容を説明する。
### docker-compose.dev.yml
Docker Composeを使用して、Next.jsアプリケーション（next_app）とPostgreSQLデータベース（postgres-db）の2つのコンテナを定義し、実行するための設定をしている。それぞれのコンテナの名前は"next_app"と"db"としている。
NODE_ENV=developmentという環境変数が設定されており、開発環境の設定に特化している。
PostgreSQLは、高度に拡張可能で標準SQLに準拠したオープンソースのリレーショナルデータベース管理システム（RDBMS)である。
Docker Composeは、複数のコンテナを一緒に定義し、管理するためのツールである。
### docker-compose.yml
next_appコンテナを実行するための設定が書かれている。
ビルドに使用するDockerfileが`Dockerfile`であると定義しており、本番環境の設定をしている。
###Dockerfile
Next.jsアプリケーションのためのDockerイメージを構築するためのDockerfileである。本番用実行コマンド: CMD ["node", "server.js"]を使用して、本番用のサーバーを起動している。
###Dockerfile.dev
Next.jsアプリケーションのためのDockerイメージを構築するための設定をしている。アプリケーションの依存関係をインストールし、開発環境をセットアップしている。


## プロジェクトのコンテナ内での開始
コンテナが構築され、起動すると、VS Codeはそのコンテナ内でプロジェクトまたはフォルダを開く。これにより、ローカルマシンの設定や依存関係に影響されることなく、一貫した開発環境で作業できる。