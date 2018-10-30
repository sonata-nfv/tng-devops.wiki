# Liveness and Readiness probes

In order to enable automatic status recognition from kubernetes of microservices deployed within the cluster, endpoints for liveness and readiness probes can be added in the definition of the deployments. In the following sections, we will cover the way of kubernetes to handle both probes and the changes that we need to implement in the microservices to enable it.

## Concepts

Extracted from kubernetes [documentation](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/):

### Liveness:

Many applications running for long periods of time eventually transition to broken states, and cannot recover except by being restarted. Kubernetes provides liveness probes to detect and remedy such situations.

### Readiness probe:

Sometimes, applications are temporarily unable to serve traffic. For example, an application might need to load large data or configuration files during startup. In such cases, you don’t want to kill the application, but you don’t want to send it requests either. Kubernetes provides readiness probes to detect and mitigate these situations. A pod with containers reporting that they are not ready does not receive traffic through Kubernetes Services.

## Probes types:

There are three kinds of probes that can be created:
* HTTP
* TCP
* Command 

### Liveness probe example, the tng-rep microservice:
We have three options to implement the readiness probe for the tng-rep microservice. We will address all of them for this microservice.

#### HTTP:
In case of http, tng-rep is a web server based microservice and we have implemented a response in the endpoint `http://tng-rep:/ping` with the content `'{"ping": "pong"}'` and 200. If the service is not alive or not yet started then we will have a timeout.

**NOTE:** Any code greater than or equal to `200` and less than `400` indicates success. Any other code indicates failure.

The configuration of the kubernetes deployment will have the following fields for the readiness probe.

```yaml
    livenessProbe:
      httpGet:
        path: /ping
        port: 4012
      initialDelaySeconds: 3
      periodSeconds: 3
```

Aditionally, the `periodSeconds` field specifies that the kubelet should perform a liveness probe every 3 seconds. The `initialDelaySeconds` field tells the kubelet that it should wait 3 seconds before performing the first probe

### TCP:
In case of TCP, the kubelet will attempt to open a socket to your container on the specified port. If it can establish a connection, the container is considered healthy, if it can’t it is considered a failure. For this microservice the port we will check is the 4012.

The configuration of the kubernetes deployment will look like:

```yaml
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 20
```

The initialDelaySeconds and periodSecods are the same used in HTTP.

### Command:
In case we don't expose http or a port for the microservice we have 






