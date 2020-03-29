**This repo is discontinued currently, further information can be found in [here](https://github.com/rwth-acis/CAE-LiveDeploy).**

# Setting up the correct URLs
**Note:** Instead of change the environment variables directly in the Dockerfile, you can also overwrite
them by extending the Docker run command in the Docker Job. See the corresponding section on the [[Jenkins Configuration Wiki page|Jenkins-Configuration#change-used-urls]]

Within the Dockerfile several environment variables which are used in the later CMD operation are set.
Among others, the Url to Jenkins and the Url/Ip of the machine on which the Docker container will be running are set.
These variables needs to be configure with respect to your network configuration. Therefore, replace the
JENKINS_URL and DOCKER_URL in the Dockerfile.

For example:

```
[...]
# Urls
ENV JENKINS_URL http://192.168.2.101:8000
ENV DOCKER_URL http://192.168.2.101
[...]
```