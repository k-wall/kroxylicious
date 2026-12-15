These manifests demonstrate the operator generating Kubernetes `NetworkPolicy` resources for a
`KafkaProxy`, driven by a declarative `KafkaProxyNetworkPolicy` custom resource.

The `KafkaProxyNetworkPolicy` in this example (`06.KafkaProxyNetworkPolicy.simple.yaml`) declares:
* `defaultIngress: deny-all` - any `KafkaProxyIngress` attached to the proxy with no entry here is
  denied all ingress
* an entry for the `cluster-ip` `KafkaProxyIngress` which allows ingress only from clients running
  in the `my-proxy` namespace
* `allowEgressToClusterDns: true` so the proxy pod can still resolve the backend cluster's
  bootstrap address
* `allowIngressForMetrics` so a Prometheus (or similar) running in a `monitoring` namespace could
  scrape the proxy's metrics endpoint

Generation of egress rules for `KafkaService` and `KafkaProtocolFilter` targets isn't implemented
yet, so `defaultEgress` is set to `allow-all`. Otherwise, the proxy would have no declared route to
the backend Kafka cluster referenced by the `KafkaService` and connections would be refused.

For the purposes of this example we use:
* an in-cluster Apache Kafka provided by [Strimzi](https://strimzi.io/), running in the same
  `my-proxy` namespace as the proxy

**Your cluster's CNI must enforce `NetworkPolicy`.** The operator will happily generate the
`NetworkPolicy` resources on any cluster, but several common local setups never enforce them, so
traffic flows regardless of what's generated:
* Plain `minikube` doesn't enforce `NetworkPolicy` by default. Start (or restart) it with a
  `NetworkPolicy`-capable CNI: `minikube start --cni=calico`. If that doesn't take effect on an
  existing cluster, recreate it: `minikube delete && minikube start --cni=calico`.
* Plain `kind`'s default CNI (`kindnet`) doesn't enforce `NetworkPolicy` either; use a
  `NetworkPolicy`-capable CNI such as Calico instead.

If step 8 below succeeds instead of timing out, this is almost certainly why.

To try this example out:
1. Install `kubectl`
2. Install the Strimzi operator into the `my-proxy` namespace:
   ```
   kubectl create ns my-proxy
   kubectl create -f 'https://strimzi.io/install/latest?namespace=my-proxy' -n my-proxy
   ```
3. `cd` to this directory
4. `kubectl apply -f .`
5. Wait for the Kafka cluster to be ready:
   `kubectl wait kafka/my-cluster -n my-proxy --for=condition=Ready --timeout=300s`
6. Confirm the operator generated the expected `NetworkPolicy` resources:
   ```
   kubectl get networkpolicy -n my-proxy
   ```
   You should see, amongst others, `kafkaproxy-ingress.simple`,
   `kafkaproxy-egress.simple` and `kafkaproxyingress-ingress.cluster-ip`.
7. Produce and consume from within the `my-proxy` namespace, which the policy allows:
   ```
   kubectl exec -it my-cluster-dual-role-0 -n my-proxy -- /bin/bash ./bin/kafka-console-producer.sh --bootstrap-server my-cluster-cluster-ip-bootstrap.my-proxy.svc.cluster.local:9292 --topic mytopic
   kubectl exec -it my-cluster-dual-role-0 -n my-proxy -- /bin/bash ./bin/kafka-console-consumer.sh --bootstrap-server my-cluster-cluster-ip-bootstrap.my-proxy.svc.cluster.local:9292 --topic mytopic --from-beginning
   ```
8. Confirm the policy denies clients outside the `my-proxy` namespace. Run a Kafka producer from a
   throwaway pod in `default`, using the same Kafka image as the cluster so the client tools are
   guaranteed to be present; the connection should time out rather than succeed:
   ```
   KAFKA_IMAGE=$(kubectl get pod my-cluster-dual-role-0 -n my-proxy -o jsonpath='{.spec.containers[0].image}')
   echo "hello" | kubectl run kafka-producer-test --rm -i --restart=Never --image="$KAFKA_IMAGE" -n default -- \
     ./bin/kafka-console-producer.sh --bootstrap-server my-cluster-cluster-ip-bootstrap.my-proxy.svc.cluster.local:9292 \
     --topic mytopic --producer-property max.block.ms=5000
   ```
9. Try widening or narrowing access by editing `spec.kafkaProxyIngresses[0].allowIngressFrom` in
   `06.KafkaProxyNetworkPolicy.simple.yaml`, then re-apply it and repeat steps 6-8.
