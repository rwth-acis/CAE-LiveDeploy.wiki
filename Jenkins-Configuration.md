**This repo is discontinued currently, further information can be found in [here](https://github.com/rwth-acis/CAE-LiveDeploy).**

# Jobs Configuration

On this page the configuration for the two needed jobs in Jenkins is described.

Both jobs are scheduled by CAE using the Jenkins RESTful API of Jenkins <https://wiki.jenkins-ci.org/display/JENKINS/Remote+access+API>.

## Needed Plugins
In order to fetch the repository of the application you need to install the plugins **"Git plugin"** and **"GitHub plugin"** must be installed.

## Build Job
This job is responsible to build the microservices of the application.

## General Configuration
Please configure the job as depicted in the following screenshot.
[[https://github.com/rwth-acis/CAE-LiveDeploy/blob/master/Jenkins/BuildJob.png|alt=Build Job]]
 
### Build Triggers
In order to allow the job to be scheduled remotely, under the "Build Triggers" section of the job configuration
the option "Trigger builds remotely (e.g., from scripts)" must be enabled. To protect the execution of the job
you need to set an authentication token. This token must be also configured in the service properties of the code generation service. See [[CAE Configuration|CAE-Configuration]].

### Shell Script
The build job uses a custom shell script to build the microservices separately.

```bash
for dir in microservice-*/ ; do
    (cd $dir && ant clean_before_build generate_configs clean_after_build)
done
```

### Archive Artifacts
The following artifacts needs to be archived using the **Archive the artifacts** action in the **Post-build actions** section.

```
microservice-*/service/,microservice-*/lib/,microservice-*/etc/,microservice-*/db/,frontendComponent-*/
```

## Docker Job
This job builds the Docker image and start a Docker container in which the application is running.

### General configuration
Please configure the job as depicted in the following screenshot.
[[https://github.com/rwth-acis/CAE-LiveDeploy/blob/master/Jenkins/DockerJob.png|alt=Docker Job]]

### Build Triggers
This job needs also to be configured to be schedulable remotely by CAE. Therefore, follow the same steps as described in the **Build Triggers** section of the **Build Job**. Please note, that the two jobs must use
the same authentication token.

### Shell Script
In order to build the Docker image and start the application the following shell script is used in this job.

Please note, that you need to replace the **PATH_TO_THE_DOCKERFILE** string  with the path to which you have
cloned this repository, e.g. **/var/CAE-LiveDeploy/**. (Without the dot)

```bash
docker ps | grep cae-deployment | grep -o "^[a-z0-9]*" | xargs --no-run-if-empty docker stop
docker ps -a | grep cae-deployment | grep -o "^[a-z0-9]*" | xargs --no-run-if-empty docker rm
(cd PATH_TO_THE_DOCKERFILE && docker build -t cae-deployment .)
docker run -p 8087:8087 -p 8086:8086 -d cae-deployment
```

### Change Used Urls

If you want to change the Url of Jenkins from which a Docker container is fetching the built application, you can change the run command the following. For example, if you want to use the Url "http://myjenkins.de:8000"
you need to inject the environment variable "JENKINS_URL":

```
docker run -e "JENKINS_URL=http://myjenkins.de:8000" -p 8087:8087 -p 8086:8086 -d cae-deployment
```

Or, if you want to change the Url of the machine on which the Docker container is running and which is used in the deployed widget, you can inject it by:

```
docker run -e "DOCKER_URL=http://mydocker.de" -p 8087:8087 -p 8086:8086 -d cae-deployment
```
Please note, that you must not use a port in this Url.

Alternatively, you could also change the environment variables directly in the Dockerfile. See [[Dockerfile Configuration|Dockerfile-Configuration]].