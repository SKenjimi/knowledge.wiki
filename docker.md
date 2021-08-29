# container
## Jenkins
[docker-composeでのJenkins構築](https://qiita.com/KWS_0901/items/34d09b472bea9f5227a7)
## knowledge
[knowledgeの構築](https://syachiku.net/knowledge-install/)

[docker-knowledgeのDockerFile Github](https://github.com/support-project/docker-knowledge)

DockerFileのダウンロード
`$ git clone https://github.com/support-project/docker-knowledge.git`

## CentOS 8
[CentOS 8のイメージダウンロード・起動](https://qiita.com/witchcraze/items/bc05f8fd90bea2dc333f)

`$ sudo docker pull centos:8`

`$ sudo docker images`

`$ sudo docker run -it --rm centos:8 /bin/bash`

-it : コンテナの標準入力を開く、ttyを使う

--rm : 実行完了後にコンテナを削除する


# install
## 手順
[dockerインストール(Ubuntu)](https://qiita.com/tkyonezu/items/0f6da57eb2d823d2611d)

[dockerインストール(Ubuntu 20.04LTS)](https://qiita.com/nanbuwks/items/0ba1d13b3cd27e5c6426)

アップデート

`$ sudo apt-get update`

前提ソフトウェアのインストール

`$ sudo apt install apt-transport-https ca-certificates curl software-properties-common`

GPG公開鍵のインストール

`$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`$ sudo apt-key fingerprint 0EBFCD88`

aptリポジトリの設定

`$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

docker-ceのインストール

`$ sudo apt update`

`$ apt-cache policy docker-ce`

`$ sudo apt install docker-ce`

状態確認

`$ sudo systemctl status docker`

一般ユーザーで実行できるようにする

`$ sudo usermod -aG docker <アカウント名>`