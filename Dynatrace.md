# Entity selector

# Database service 
Pour récupérer les services indirects : DB, ...
```bash
"entitySelector": "type(service),toRelationships.calls(type(service),tag(key:VALUE)),agentTechnologyType(N/A)"
```

## GCP

### Les types
VM instances 
		
### Kubernetes
Kubernetes clusters
```bash
type("cloud:gcp:k8s_cluster")
```
#### Nodes
```bash
type("cloud:gcp:k8s_node")
```
#### Pods
```bash
type("cloud:gcp:k8s_pod")
```
##### Container
```bash
type("cloud:gcp:k8s_container")
```
Apigee proxies
```bash

```
App Engine applications
```bash

```
Cloud Run revisions
```bash
type("cloud:gcp:cloud_run_revision")
```

Cloud Composer Environments
```bash
type("cloud:gcp:cloud_composer_environment")
```
VPC Access Connectors
```bash

```
PubSub Topics
```bash
"type": "cloud:gcp:pubsub_topic"
```
	
Google instance group
```bash
"type": "cloud:gcp:instance_group"
```
		
Google autoscaler
```bash
"type": "cloud:gcp:autoscaler"
```

### Exemple : Cloud Run
Ajouter dans la zone de management d'un projet GCP les instances Cloud Run : cloud:gcp:cloud_run_revision
```bash
"entitySelector": "type("cloud:gcp:cloud_run_revision"),fromRelationships.isChildOf(<entitySelector pour selectionner le projet>)"
```
Vous pouvez faire de même pour les autres éléments contenus dans le projet. Pour voir les éléments dans un projet GCP
```bash
curl -X 'GET' \
  'URL/v2/entities/PROJECTID' \
  -H 'accept: application/json; charset=utf-8' \
  -H 'Authorization: Api-Token TOKEN'
```