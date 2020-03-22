# Node
## StoragePath(-P)
**必須コマンド**  
[Type][Mode],[Path]...
#### disktype
`0: Manual 1: Storage1 2: Storage2 3:Storage3 4:Storage4 5: Storage5... 9: Storage9`
#### diskmode
`0: IDEMode(default) 1: VirtIOMode `
### 例
各ディスクサイズは100Mとした場合  
|DiskType|StorageMode|Command|用途|
|---|---|---|---|
|Manual|VirtIO|-P 1,/home/yoneyan -s 100|/home/yoneyan以下にストレージを作成|
|Manual|VirtIO|-P 1,/home/yoneyan,0,/home/yoneya1 -s 100,100 |/home/yoneyan,/home/yoneyan1にストレージを作成|
|Storage1|VirtIO|-P 11,,11 -s 100,100|Storage1に二台のストレージを作成|
|Storage3,Storage5|IDEmode|-P 30,,50 -s 100,100|Storage3,5のストレージを作成|

ブートディスクは -Pの最初のストレージが設定されています。（現時点ではブートディスクの変更できません。）

## Type(-t)
0: Manual 1: Auto  
|項目|内容|
|---|---|
|Manual|CDROMマウントよりVM作成|
|Auto|イメージからVM作成|
TypeをAutoに選択した場合、Imageコマンドと一緒に使用します。  
-i ubuntu,18.04 <- (イメージ名：ubuntu、タグ：18.04）  
### 例

## network(-N)
0: Default 1: VirtIOMode (2: e1000)  
()は未実装  
|項目|内容|
|---|---|
|Default|Default vNIC|
|VirtIOMode|VirtIO vNIC|
### 例
->(-N 0,br100,br200)  

## コマンド例
テスト環境  
|IP|HostName|
|---|---|
|127.0.0.1:50100|TestNode|

CPU: 10,Mem: 1000M,OnlyAdmin:True,Storage: 1,/home/yoneyan,ID: 10とします  

Adminユーザ  
|User|Pass|
|---|---|
|test|test|

**Get**
`node get all -H 127.0.0.1:50200 -u test -p test`  
**Add**
`add TestNode 127.0.0.1:50100 -c 10 -m 1000 -a true -P 1,/home/yoneyan -i 10 -H 127.0.0.1:50200 -u test -p test`  
**Remove**
`node remove 0 -H 127.0.0.1:50200 -u test -p test`  
**Stop**
`node stop -H 127.0.0.1:50100 -u test -p test`  

**Test**
`vm create -n test100 -c 1 -m 1024 -P 11,,11, -s 10240,10240 -a false -r 10 -i test -I test -T 1 -g otaku`