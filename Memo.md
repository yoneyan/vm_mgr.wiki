## gRPC
`protoc -I . ./grpc.proto \
-I$GOPATH/src \
-I$GOPATH/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
--grpc-gateway_out=logtostderr=true:./proto-gateway/ \
--go_out=plugins=grpc:./proto-go/`

## WebSocket noVNC
`http://localhost:8080/console/vnc.html?host=localhost&port=8081&path=api/[groupuuid]/[vmname]/vnc`

## NodeのVMが起動しないとき
`echo "allow all" | sudo tee /etc/qemu/${USER}.conf`  
`echo "include /etc/qemu/${USER}.conf" | sudo tee --append /etc/qemu/bridge.conf`  
`sudo chown root:${USER} /etc/qemu/${USER}.conf`  
`sudo chmod 640 /etc/qemu/${USER}.conf`  