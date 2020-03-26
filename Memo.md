## gRPC
`protoc -I . ./grpc.proto \
-I$GOPATH/src \
-I$GOPATH/src/github.com/grpc-ecosystem/grpc-gateway/third_party/googleapis \
--grpc-gateway_out=logtostderr=true:./proto-gateway/ \
--go_out=plugins=grpc:./proto-go/`

## WebSocket noVNC
`http://localhost:8080/console/vnc.html?host=localhost&port=8081&path=api/[groupuuid]/[vmname]/vnc`