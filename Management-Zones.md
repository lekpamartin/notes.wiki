# Database service 
Ajouter dans la zone de management les services indirects : DB, ...
```bash
"entitySelector": "type(service),toRelationships.calls(type(service),tag(key:VALUE)),agentTechnologyType(N/A)"
```

# GCP

## Cloud Run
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
## Les autres types
	VM instances 
		
		
	Kubernetes clusters

	Apigee proxies

	App Engine applications

	Cloud Run revisions
```bash
cloud:gcp:cloud_run_revision
```

	Cloud Composer Environments

	VPC Access Connectors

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