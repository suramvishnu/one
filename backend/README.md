# NovaStack — Java DevOps Website

A beginner-friendly Maven WAR website with a modern landing page, packaged for Tomcat and deployed as a Docker Swarm service.

## Project layout

- `src/main/webapp/` — website HTML, CSS and JavaScript
- `pom.xml` — Maven WAR build
- `Docker-app/Dockerfile` — packages the WAR into Tomcat
- `compose.yml` — Docker Swarm service definition
- `Jenkinsfile` — nine CI/CD stages

## Build locally

Requires JDK 17 and Maven:

```bash
mvn clean package
ls -lh target/ROOT.war
```

## Build and run with Docker

```bash
docker build -t java-devops-website:latest -f Docker-app/Dockerfile .
docker run --rm -p 8080:8080 java-devops-website:latest
```

Open `http://localhost:8080`.

## Deploy to Docker Swarm

First ensure the Docker Swarm manager is initialized and the image is available in a registry:

```bash
export DOCKERHUB_USER=YOUR_DOCKERHUB_USERNAME
docker stack deploy --with-registry-auth -c compose.yml myapp
docker stack services myapp
```

Open `http://MANAGER_PUBLIC_IP:8080` after allowing TCP 8080 in the EC2 security group.

## Jenkins setup required

Create/configure these Jenkins items before running the Jenkinsfile:

- Maven tool installation named `mymaven`
- SonarQube server named `mysonar`
- SonarQube webhook to `https://YOUR_JENKINS_URL/sonarqube-webhook/`
- Docker Hub username/password credential ID `dockerhub`
- Jenkins agent label `prod`, with Java 17, Maven, Docker CLI/daemon and Trivy installed
- SonarQube Scanner for Jenkins and Pipeline, Git, Maven Integration and Docker Pipeline plugins

### Important adjustments

1. Replace `YOUR_DOCKERHUB_USERNAME` in `Jenkinsfile`.
2. Configure the Nexus Artifact stage with your actual Nexus host, repository and credentials. The current stage archives the WAR in Jenkins; it does not upload to Nexus yet.
3. Ensure the `prod` agent is the Swarm manager (or has secure access to that manager's Docker daemon).
4. The sample site is static and does not require a database. Do not add a MySQL container unless your Java application actually needs one.
5. Keep Nexus, Jenkins and Docker registry credentials in Jenkins Credentials, not in source files.
