Welcome to the prometheus on CeresDB wiki!

# Build
```
git@github.com:CeresDB/prometheus.git
git branch ceresdb
go build ./cmd/prometheus
```

# Run
1. Start [ceresdb server](https://github.com/ceresdb/ceresdb#get-started) 
2. Start prometheus server
3. `/api/v1/query` `/api/v1/query_range` will automatically query data in ceresdb server via custom remote query api.

# Config
- https://code.alipay.com/neo/prometheus/blob/16bcbdaac510f1e5be7e532f7060a8a6f95e05d5/storage/remote/ceresdb/env.go#L45
- set environment variable `HackRemoteWrite` to `true`, `/api/v1/write` will write data to CeresDB via gRPC interface. Used for data ingress
# How
CeresDB add some glue code inside Prometheus to communicate with it.
<img width="855" alt="image" src="https://user-images.githubusercontent.com/3848910/173349145-d66be65c-4b3d-4b9b-853d-7919d6f5c583.png">
