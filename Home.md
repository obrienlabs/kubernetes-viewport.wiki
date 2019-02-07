# Project

A conglomeration of helm/chart code from ONAP (Bell and Amdocs)

  https://git.onap.org/oom/tree/kubernetes/onap

  https://git.onap.org/logging-analytics/tree/reference

Code developed as a HEAT based demo in July 2017 in

  https://github.com/obrienlabs/onap-demo

Code developed over the years for the Heartrate iOS app backend/js/canvas code in 

  https://github.com/obrienlabs/biometric

# scope
This project uses REST calls to the kubernetes API from inside a container running on the same cluster.
The war has the capability to run an external Process (a sh script) directly on the host - only if it is run as a native java process directly on the host - not in a docker container under k8s.

# deployment

`sudo git clone git@github.com:obrienlabs/kubernetes-viewport.git`

`sudo helm delete kubernetes-viewport --purge`

`sudo make all`

`sudo helm install local/kubernetes-viewport -n kubernetes-viewport --namespace onap --set kubernetes-viewport.enabled=true`

`kubectl get pods --all-namespaces`

`onap          kubernetes-viewport-kubernetes-viewport-67f955ff67-q6mg4   2/2       Running   0          1m`

`ubuntu@ip-172-31-30-96:~/_ons/kubernetes-viewport/kubernetes-viewport-chart$ kubectl get services --all-namespaces`
`NAMESPACE     NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE`
`onap          kubernetes-viewport    NodePort    10.43.252.115   <none>        8080:30511/TCP   2m`

`ubuntu@ip-172-31-30-96:~/_ons/kubernetes-viewport/kubernetes-viewport-chart$ curl http://127.0.0.1:30511/kubernetes-viewport/rest/health/health`

`true`



# Use Cases
## UC1: deployment status
format can be prefiltered in gui format for consumption by a JS canvas front end for example or a LatLong Google Maps object
## UC2: deployment failure root cause
Talking with Mike - pull in ELK (elasticsearch logs filtered on the pod - application logs only right now) or k8s, system logs or prometheus metrics
# Requirements
# Schema
## Data Model
* Deployment
* Region
* Pod (type: Infra, Sidecar, VNF) (attribute: ) (operation: )
* Container

## JSON schema
# API
## servers
* [http://ons.onap.info:30511/kubernetes-viewport/rest/health/health](http://ons.onap.info:30511/kubernetes-viewport/rest/health/health)


## REST API V1
* subset of [https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#-strong-read-operations-pod-v1-core-strong-](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.11/#-strong-read-operations-pod-v1-core-strong-)
* GET /deploy/pods
* GET /deploy/failure/rootcause

# Deployments

# DevOps
## images
https://hub.docker.com/r/oomk8s/kubernetes-viewport/tags
## Building

`
  # docker only for testing - use kubernetes chart for staging
  docker stop kubernetes-viewport
  docker image rm oomk8s/kubernetes-viewport
docker rmi $(docker images -f "dangling=true" -q)
  cd ..
  sudo mvn clean install -U
  cd kubernetes-viewport-docker-root/
  ./build.sh 
  sudo docker run -d -it --rm --name kubernetes-viewport -p 8888:8080 oomk8s/kubernetes-viewport:latest 
  docker logs -f kubernetes-viewport
  curl http://127.0.0.1:8888/kubernetes-viewport/rest/health/health

mkdir: target: File exists

Sending build context to Docker daemon  17.14MB

Step 1/2 : FROM tomcat:8.0.48-jre8

 ---> e072422ca96f

Step 2/2 : COPY target/kubernetes-viewport-*-SNAPSHOT.war /usr/local/tomcat/webapps/kubernetes-viewport.war

 ---> 0f57337475ba

Successfully built 0f57337475ba

Successfully tagged oomk8s/kubernetes-viewport:latest

oomk8s/kubernetes-viewport   latest              0f57337475ba        Less than a second ago   575MB

Authenticating with existing credentials...

Login Succeeded

The push refers to repository [docker.io/oomk8s/kubernetes-viewport]

359399d7dec0: Pushed 

7a5faefa0b46: Mounted from library/tomcat 

... 
e27a10675c56: Mounted from library/tomcat 

0.0.1: digest: sha256:ca0a202164680c1bdafaa4ecec39316c7715c32deb537b10b1d25de744fa8f24 size: 3048`

# Kubernetes API


Kubernetes API
follow https://kubernetes.io/docs/reference/kubectl/jsonpath/
Take the ~/.kube/config server and token and retrofit a rest call like the curl below
curl -k -H "Authorization: Bearer $TOKEN" -H 'Accept: application/json' $K8S-server-and-6443-port/api/v1/pods | jq -r .items[0].metadata.name
heapster-7b48b696fc-67qv6

# triage
Constructor threw exception; nested exception is java.lang.NoClassDefFoundError: com/fasterxml/jackson/databind/exc/InvalidDefinitionException

fix: move to <jackson-2-version>2.9.4</jackson-2-version>

# Design Issues
## DI1: REST call from inside container to Kubernetes API
`kubectl exec -it kubernetes-viewport-kubernetes-viewport-67f955ff67-q6mg4 -n onap bash -c kubernetes-viewport

root@kubernetes-viewport-kubernetes-viewport-67f955ff67-q6mg4:/usr/local/tomcat# curl -k -H "Authorization: Bearer QmFzaWMgUVV...dGFrNHhNdz09" -H 'Accept: application/json' https://ons.onap.info:8880/r/projects/1a7/kubernetes:6443/api/v1/pods

.....
"image": "nexus3.onap.org:10001/adfinissygroup/k8s-mariadb-galera-centos:v002",

`