# User
例として、コントローラノードは以下の条件下で行います。
|Base|内容|
|---|---|
|host|127.0.0.1:50200|
|adminuser|test|
|adminpass|test|

現時点ではAdministratorアカウントのみで「ユーザの追加、削除、検索」できます。

## Create
|user|pass|
|---|---|
|test1|test1|  
`./client user add test1 test1 -H 127.0.0.1:50200 -u test -p test`

## Remove
`./client user remove test1 test1 -H 127.0.0.1:50200 -u test -p test`

## Get
`./client user get all -H 127.0.0.1:50200 -u test -p test`