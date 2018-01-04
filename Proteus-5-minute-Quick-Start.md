## Overview

Netifi Proteus is a next generation microservices platform that combines the functionality of API Gateway, and a Service Mesh. Unlike legacy API Gateways, and Meshes, Proteus is built using RSocket. It is completely async, reactive, and supports streaming. Proteus has two main components – the Proteus client, and Proteus Router.

The Proteus Router routes requests between clients either directly or via other Routers.  Routers discover other routers using the SWIM protocol. This always Routers to scale horizontally to very large clusters.

The Proteus Client connects to the Router. Discovery is handled through a seed node, and then information about the different Router nodes are sent to the client. When a client connects to the router it provides a destination and group. The destination is unique to each connection to the router and used to route requests point-to-point. The group is used to route messages to a group of destinations. 

## Prerequisites

You need the following items installed on your machine to run the quick-start:

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Docker](https://docs.docker.com/engine/installation/)
- [Java 1.8+](https://www.java.com/en/download/help/download_options.xml)
- [protoc](https://github.com/google/protobuf#protocol-compiler-installation)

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

### Start the Router

Once the project is built you need to start the router. Proteus Router is packaged as Docker container. To start the router run the following command in another terminal window:

```
docker run -p 8001:8001 -p 7001:7001 -e ROUTER_SERVER_OPTS='-Dnetifi.authentication.0.accessKey=7685465987873703191 -Dnetifi.authentication.0.accessToken=PYYgV9XHSJ/3KqgK5wYjz+73MeA= -Dnetifi.authentication.0.accountId=100' netifi/proteus
```

### Start the Quick Start Server
Back in the proteus-quickstart directory start up the service:

```
./gradlew :service:run
```

This will startup a simple service that that connections to the router. 

### Run the Client

Open another terminal window and go the proteus-client directory. In the directory run the following command:

```
./gradlew :client:run
```

The client will startup, connect to the router, and send a message to the service.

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