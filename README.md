# k8s-docker-kafka

Archived. This was built for Kafka on Kubernetes in 2017 and isn't maintained. Use the official `apache/kafka` image, or [Strimzi](https://strimzi.io) on Kubernetes.

Kafka docker image for kubernetes.

Example of deploy cluster to kubernetes.

## Features
* Support scaling
* Auto rebalancing on expanding cluster

## Example

* Replication Controller - kafka-rc.yaml
* Service - kafka-service.yaml

Don't forget set ENABLE_AUTO_EXTEND environment variable to true.

## Credits

Based on [cloudtrackinc/kubernetes-kafka](https://github.com/cloudtrackinc/kubernetes-kafka). See [NOTICE](NOTICE).

## License

Apache License 2.0, see [LICENSE](LICENSE).
