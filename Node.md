# Node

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