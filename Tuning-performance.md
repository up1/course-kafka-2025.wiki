# Tuning performance

## 1. [Compression data](https://docs.confluent.io/cloud/current/client-apps/optimizing/throughput.html#compression)
* lz4 (recommended for performance)
* snappy
* zstd
* gzip
* none = default

[Producer](https://docs.confluent.io/platform/current/installation/configuration/producer-configs.html), [Topic](https://docs.confluent.io/platform/current/installation/configuration/topic-configs.html) and [Broker](https://docs.confluent.io/platform/current/installation/configuration/broker-configs.html)
```
compression.type=none
```

### Reference websites
* https://www.confluent.io/blog/apache-kafka-message-compression/


