# Stream-Kafka-Alerts-into-Elasticsearch

> A Docker Compose-powered local streaming lab that runs Kafka and Elasticsearch together from compose.yaml.
> A factory event stream that publishes nine synthetic readings to the factory-alerts Kafka topic and prints their delivery confirmations.
> A replay-safe incident search that returns four critical events before and after the same event IDs are published again.
> Add an Elasticsearch aggregation that ranks machines by critical-incident count.

See the full design document here: [View Design Document](./design.html)
