This page contains the analysis done for each one of the 5GTANGO components about the changes needed for making them highly available, by using Kubernetes.

# Context
We're going to use Kubernetes for deploying our V&V/SP platforms. This implies changes on each existing container at different levels. Some of them we might find that the effort to do such an adaption does not compensate for the gains. This should be the conclusion of such an analysis.

# Analysis
Please try to ask these questions per container to do the analysis:
* Is your service stateless? Most of the REST APIs are stateless.
* If not:
  * Can you store the states in an external database?
  * If we have a load balancer on front of your service and we have 3 replicas UP. Is there any issue to which container receive the message?
  * Does your container uses rabbitmq? Do you see any issue having multiple replicas and controlling which replica is taking the data and processing it?
  * Best Deployment strategy? Anti-affinity, Affinity. To which container?

## broker
## functionlifecyclemanagement
## influxdb
## mongo
## placementexecutive
## placementplugin
## pluginmanager
## servicelifecyclemanagement
## son-monitor-manager
## son-monitor-postgres
## son-monitor-prometheus
## son-monitor-pushgateway
## son-monitor-snmpmng
## son-postgres
## son-sp-infrabstract
## specificmanagerregistry
## tng-api-gtw

* Is it stateless? Currently, yes. We have to design the best integration with User Management, and redo this analysis.

## tng-cat
## tng-gtk-common

- Is it stateless? No
- Can you store the states in an external database? Yes. Currently, and while the packager unpackages the package, the ID of the process is kept in memory. We need to store it in a DB (Redis, e.g.)
- If we have a load balancer on front of your service and we have 3 replicas UP. Is there any issue to which container receive the message? The component supports the following features:
  * package upload: 
  * package download:
  * package queries:
  * service queries:
  * function queries:
- Does your container uses rabbitmq? Do you see any issue having multiple replicas and controlling which replica is taking the data and processing it?
- Best Deployment strategy? Anti-affinity, Affinity. To which container?

## tng-gtk-sp
- Is it stateless? No

- Can you store the states in an external database? Yes, it uses a PostgreSQL DB to store the requests.
- If we have a load balancer on front of your service and we have 3 replicas UP. Is there any issue to which container receive the message? The component supports the following features:
  - (lifecycle change) requests (service and slice creation and termination) creation: requests are saved (in the PostgreSQL) and messages sent (to RabbitMQ) -- if the container goes down in between these two actions, the request will always stays in the NEW status (add a transaction?);
  - requests updating: messages are received (from RabbitMQ) and requests updated  -- if the container goes down in between these two actions, the message will be lost, with the request status never being updated (to INSTANTIATING, ERROR or READY) (add a transaction?);
  - requests queries:
  - placement policies
  - records queries:
  - service queries:
  - function queries:
- Does your container uses rabbitmq? Do you see any issue having multiple replicas and controlling which replica is taking the data and processing it? It uses to communicate with the MANO
- Best Deployment strategy? Anti-affinity, Affinity. To which container?

## tng-gtk-vnv

- Is it stateless? No

- Can you store the states in an external database?
- If we have a load balancer on front of your service and we have 3 replicas UP. Is there any issue to which container receive the message? The component supports the following features:
  - package upload: 
  - package download:
  - package queries:
  - service queries:
  - function queries:
- Does your container uses rabbitmq? Do you see any issue having multiple replicas and controlling which replica is taking the data and processing it?
- Best Deployment strategy? Anti-affinity, Affinity. To which container?

## tng-policy-mngr

## tng-portal
## tng-rep
## tng-sdk-package
## tng-sec-gtw
## tng-sla-mgmt
## tng-slice-mngr
## wim-adaptor




