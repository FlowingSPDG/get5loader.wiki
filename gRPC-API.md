get5-web-go supports gRPC API for internal usage.  
There's a [.proto](https://github.com/FlowingSPDG/get5-web-go/blob/master/server/proto/get5-web-go.proto) file but some of them are not supported yet.  

You can look into grpc client examples for [Go](https://github.com/FlowingSPDG/get5-web-go/blob/master/grpc/go/main.go) and [NodeJS](https://github.com/FlowingSPDG/get5-web-go/blob/master/grpc/nodejs/app.js).  

You can CREATE/READ/UPDATED/DELETE resources on get5-web.  
and most importantly,it supports MatchEventStreaming API.  
MatchEventStreaming API will relay CSGO server's match event to all connected gRPC clients.  
so you can handle those informations to detect match winners, player stats, and etc.  
