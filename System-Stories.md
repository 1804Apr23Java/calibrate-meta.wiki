## Stories
System Stories:
Each service should be deployable inside a Docker Swarm container.
Repositories should be pulled with Jenkins and deploy on the EC2 continuously.
Angular static content should be continuously deployed to a container.
Services should available from a docker container to the MSA.
Kafka should be available from a Docker container to the MSA.
Hystrix	should be continuously deployed to a container in MSA.

H2 Databases to mock RDS’s should be implemented per microservice
Splunk should interface with Jenkins and provide continuous monitoring of services.
SonarQube should provide continuous inspection and be integrated with the CI pipeline.
