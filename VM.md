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

## Type(-T)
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

 **VM作成**  
例として teという名前のcore:1,memory:1024のVMを作成  
`vm create -n te -c 1 -m 1024 -P /home/yoneyan -s 10240 -N br0 -v 200 -C /home/yoneyan/Downloads/ubuntu-18.04.4-live-server-amd64.iso -a false -r 10 -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Delete**  
`vm delete 1 -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Start**  
`vm start 1 -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Stop**  
`vm stop 1 -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Get(name)**  
`vm get name test -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Get(id)**  
`vm get id 1 -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Get(all)**  
`vm get all -H 127.0.0.1:50200 -u test -p test -g otaku`  
**Get(group)**  
`vm get group -H 127.0.0.1:50200 -u test -p test -g otaku`  