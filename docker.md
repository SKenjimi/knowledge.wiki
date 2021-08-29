# container
## Jenkins
[docker-composeでのJenkins構築](https://qiita.com/KWS_0901/items/34d09b472bea9f5227a7)
## knowledge
自分のナレッジベース用にknowledgeコンテナをDockerFile/docker-composeを用いて起動する

[knowledgeの構築](https://syachiku.net/knowledge-install/)

[docker-knowledgeのDockerFile Github](https://github.com/support-project/docker-knowledge)

DockerFileのダウンロード

`~$ cd ~/docker/`

`~/docker$ git clone https://github.com/support-project/docker-knowledge.git`

docker-compose.ymlを自環境向けにカスタマイズ

`~/docker/docker-knowledge$ vi docker-compose.yml`

&nbsp;&nbsp;&nbsp; PORT 8080:8080

&nbsp;&nbsp;&nbsp; POSTGRES_PASSWORD=*****

cocker-composeから構築する

`~/docker/docker-knowledge$ sudo docker-compose up -d`

&nbsp;&nbsp;&nbsp; up : 作成と開始

&nbsp;&nbsp;&nbsp; -d : デーモン状態で起動

コンテナの起動状態を確認

`$ docker-compose ps`

## CentOS 8
[CentOS 8のイメージダウンロード・起動](https://qiita.com/witchcraze/items/bc05f8fd90bea2dc333f)

`$ sudo docker pull centos:8`

`$ sudo docker images`

`$ sudo docker run -it --rm centos:8 /bin/bash`

&nbsp;&nbsp;&nbsp; -it : コンテナの標準入力を開く、ttyを使う

&nbsp;&nbsp;&nbsp; --rm : 実行完了後にコンテナを削除する
