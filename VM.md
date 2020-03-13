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