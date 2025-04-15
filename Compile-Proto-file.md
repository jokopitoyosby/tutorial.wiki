
jalankan perintah ini di project:

```
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest    
go get google.golang.org/protobuf
```

buat file proto misal position.proto
```
syntax = "proto3";

option go_package = "github.com/jokopitoyosby/teltonika-server/proto";

message Position {
  string imei = 1;
  float lat = 2;
  float lng = 3;
  float speed = 4;
  float angle = 5;
  bytes acc = 6;
}
```
didalam root project jalankan perintah
```
protoc -I=proto --go_out=. --go_opt=module=github.com/jokopitoyosby/gps-server-telto proto/position.proto
```