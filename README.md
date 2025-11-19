# Hyperfleet broker example app

This repository contains a sample pair of golang applications using the hyperfleet-broker library at https://github.com/openshift-hyperfleet/hyperfleet-broker to publish and subscribe to a broker

To compile


```
go build -o publisher ./cmd/publisher/main.go
go build -o subcriber ./cmd/subcriber/main.go

```


Modify the `broker.yaml` file to select the broker to use and the configuration

E.g. To test it with RabbitMQ


```
# run a local rabbitmq
podman run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 8080:15672 rabbitmq:3-management

./publisher -interval 1s

```
And on the subscriber side, you can specify a simulated processing time for messages


```
./subscriber --process-time 5s
```


