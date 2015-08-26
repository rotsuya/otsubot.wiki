1. HerokuのDashboardでアプリを選択し、Redis Cloudをクリック。
2. Redis CloudのDashboardで、DB名をクリック。`Endpoint` `Redis PassWord`をメモ。
3. シェルでRedisサーバに接続し、中身を表示する。
```sh
$ redis-cli -h [Endpointのサーバ名] -p [Endpointのポート番号] -a [Redis Password] get otsubot:storage
```