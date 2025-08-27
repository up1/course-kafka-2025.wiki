# Tuning performance

## 1. [Compression data](https://docs.confluent.io/cloud/current/client-apps/optimizing/throughput.html#compression)
* lz4 (recommended for performance)
* snappy
* zstd
* gzip
* none = default

Producer and Broker
```
compression.type=
```