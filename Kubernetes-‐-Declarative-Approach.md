`kubectl apply -f=deployment.yaml` -> applying kubernetes configurations through files 


### Kubernetes cluster Pod-to-Pod communication.

1. Creating a ClusterIP service: [auth-service.yaml](https://github.com/AIKochev/kubernetes/blob/master/networking/kubernetes/auth-service.yaml) and using the internal service provided clusterIP as an environment variable in the deployment.yaml

2. Kubernetes cluster internal services env variable:
 - AUTH_SERVICE_SERVICE_HOST

3. Kubernetes internal DNS
 - auth-service.default (default being the namespace the service belongs to)
