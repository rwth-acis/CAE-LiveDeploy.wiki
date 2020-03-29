**This repo is discontinued currently, further information can be found in [here](https://github.com/rwth-acis/CAE-LiveDeploy).**

# Code Generation Service
The url of Jenkins, the names of the two jobs and the authentication token must be set in the service properties of the CAE code generation service located in the **etc/** folder of CAE.

```
[...]
jenkinsUrl=Jenkins_URL:Jenkins_Port
jenkinsJobToken=Your_Secret_Token
buildJobName=Build_Job_Name
dockerJobName=Docker_Job_Name
```