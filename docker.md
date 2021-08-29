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
