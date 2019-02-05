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

## REST API V1
* GET /deploy
* GET /deploy/failure/rootcause

# Deployments


