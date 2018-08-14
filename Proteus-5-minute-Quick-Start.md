## Overview
Netifi [Proteus](https://www.netifi.com/proteus.html) is a next generation microservices platform that combines the functionality of an API Gateway and a Service Mesh. Unlike legacy API Gateways and Meshes, Proteus is completely async, reactive, and supports streaming. Proteus has two main components – the Proteus client, and the Proteus Broker. The Proteus Broker routes requests between clients either directly or via other brokers. Brokers discover other brokers using a gossip protocol. This allows Brokers to scale horizontally to very large clusters. The Proteus Client connects to the broker. Discovery is handled through a seed node, and then information about the different Broker nodes are sent to the client. When a client connects to the broker it provides a destination and group. The destination is unique to each connection to the broker and used to route requests point-to-point. The group is used to broker messages to a group of destinations. 


## Prerequisites

You need the following items installed on your machine to run the quick-start:

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Docker](https://docs.docker.com/engine/installation/)
- [Java 1.8+](https://www.java.com/en/download/help/download_options.xml)
- [protoc 3.5+](https://github.com/google/protobuf#protocol-compiler-installation)

## Running the Quick-Start

### Clone Quick Start Project

The first step you need to run the quick start is to clone the sample project. 

```
git clone https://github.com/netifi/proteus-quickstart.git proteus-quickstart         
```

### Build the Project

After you have cloned the project change to the proteus-quickstart directory and build the project:

```
cd proteus-quickstart
./gradlew build  
```

### Start the Broker

Once the project is built you need to start the broker. The Proteus Broker is packaged and distributed as a Docker container. To start the Broker run the following command in another terminal window:

```
docker run \
-p 8001:8001 \
-p 7001:7001 \
-e BROKER_SERVER_OPTS="'-Dnetifi.authentication.0.accessKey=9007199254740991'  \
'-Dnetifi.authentication.0.accessToken=kTBDVtfRBO4tHOnZzSyY5ym2kfY=' \
'-Dnetifi.broker.admin.accessKey=9007199254740991' \
'-Dnetifi.broker.admin.accessToken=kTBDVtfRBO4tHOnZzSyY5ym2kfY=' \
'-Dnetifi.broker.ssl.disabled=true'" \
netifi/proteus
```

You can validate that the Proteus Broker is running by seeing the following message in the console:
```
 2017-12-03 21:36:04,067 INFO i.n.r.Bootstrap [main] Router started in 2266.12 milliseconds
```

### Start the Quick Start Server
Back in the proteus-quickstart directory start up the service by running the following command:

```
./gradlew :service:run
```

This will startup a simple service that connects to the broker. 

### Run the Client

Open another terminal window and go the proteus-quickstart directory. This time instead of starting the service, use a client to send a message. This can be done by running the following command:

```
./gradlew :client:run
```

The client will startup, connect to the broker, and send a message to the service.

The following is approximately the expected output from the client:

```
$ ./gradlew :client:run
...
i.n.s.Netifi [main] registering with netifi with account id 100, group quickstart.clients, and destination client1
i.n.p.q.c.Main [main] Sending 'World' to HelloService...
...
i.n.p.q.c.Main [main] message: "Hello, World! from helloservice-2782cbee-1bcd-49c9-991c-fbb88c8e26d7"
...
```

The service logs should show that it has received the message:

```
i.n.p.q.s.DefaultHelloService [reactor-tcp-nio-4] received a message -> World
```

And the Broker should show something akin to this:

```
2018-08-14 01:42:24,961 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-5] adding destination helloservice-02a3c359-3a9b-40d1-b211-17487c5079a1-1 to group quickstart.services.helloservices
2018-08-14 01:42:24,961 INFO i.n.p.b.a.ClusterSocketAcceptor [reactor-tcp-server-epoll-5] adding destination helloservice-02a3c359-3a9b-40d1-b211-17487c5079a1-1 to group quickstart.services.helloservices
2018-08-14 01:42:26,581 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-6] received new connection from destination client1-0, group quickstart.clients
2018-08-14 01:42:26,582 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-6] new destination connection from access key 9007199254740991, destination client1-0 and group quickstart.clients
2018-08-14 01:42:26,593 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-6] adding destination client1-0 to group quickstart.clients
2018-08-14 01:42:26,593 INFO i.n.p.b.a.ClusterSocketAcceptor [reactor-tcp-server-epoll-6] adding destination client1-0 to group quickstart.clients
2018-08-14 01:42:26,662 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-7] received new connection from destination client1-1, group quickstart.clients
2018-08-14 01:42:26,663 INFO i.n.p.b.a.BrokerSocketAcceptor [reactor-tcp-server-epoll-7] new destination connection from access key 9007199254740991, destination client1-1 and group quickstart.clients
```

## Challenge

Now that you have a service, client, and router successfully running. See if you can implement a ping-pong service whereby the client repeatedly pings the service, and the service always replies with a pong. An example implementation is in the [ping-pong-solution](https://github.com/netifi/proteus-quickstart/tree/ping-pong-solution) branch.

## Common problems

### Missing protoc

If you get an error like this:

```
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':service-idl:generateProto'.
> java.io.IOException: Cannot run program "protoc": error=2, No such file or directory
```

You simply need to ensure that [protoc](https://github.com/google/protobuf#protocol-compiler-installation) is installed an accessible on your PATH.