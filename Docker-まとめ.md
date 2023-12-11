# 一般にDockerとは
Dockerとは、Linaxのコンテナ技術により仮想環境を作成し、それを配布、実行するためのプラットフォームである。Dockerを使うにあたって、いくつかの用語、コマンドを覚える必要がある。使用頻度の高いコマンドをいかに表記する。

## Dockerコンテナ
Dockerコンテナとは、Dockerによって構築される仮想環境のことである。DockerコンテナはホストOSを共有しているため軽快な動作が可能であり、またコンテナ間は独立しているため互いに干渉しない。
![仮想マシンとコンテナの違い](https://knowledge.sakura.ad.jp/wp-content/uploads/2018/01/VM_Container-768x437.jpg)
## Dockerイメージ
Dockerイメージとは、Dockerコンテナの実行に必要なファイル(アプリケーションや)やメタ情報の集合である。Dockerイメージは読み取り専用の複数のイメージレイヤによって構成され、名前のとおり層構造を形成する。イメージレイヤにはDokerコンテナ実行に必要なLinaxファイルシステムとメタ情報(実行するコマンドやポート番号)が含まれる。また各レイヤは親子関係を持ち、子のイメージレイヤは親のイメージレイヤ上のファイルシステムを参照できる。(python classの継承ような感じ？)そのため、実際に実行する際は1つのレイヤとして扱うことができる。
## Dockerファイル
Dockerイメージを作成する際、ベースとなるDockerイメージに対して実行内容を記述したDockerファイルというテキストファイルを使用することで必要なDockerイメージを作成することができる。
## [Dockerhub](https://hub.docker.com/)
DockerレジストリとはDockerイメージを一元管理するためのリポジトリサービス、DockerHubにイメージの集合をリポジトリとして保存されたもののデータベースである。DockerHubのサービスコマンドを使用することで必要なDockerイメージを一括で参照したり、ダウンロードすることができる。

# このプロジェクトにおけるDocker
今回のプロジェクトではVSCode で2つのDockerコンテナを構築している。

## Dockerコンテナの構築
VSCodeは、プロジェクトルートにある Dockerfile を使用してDockerコンテナを構築する。今回は[https://github.com/oXyut/check-attendance-docker](https://github.com/oXyut/check-attendance-docker)からクローンしたディレクトリにあるDockerfile を使用する。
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
