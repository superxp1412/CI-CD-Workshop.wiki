## Experiment Steps
### Phase1: create a job(Job1) to compile code
1. create a Jenkins job: Job1
2. git plugin install (git plugin)
3. use git plugin to checkout the code from: https://github.com/superxp1412/CI-CD-Workshop.git
4. initialize Maven settings in Jenkins
5. execute Maven goals in Job1:
`clean compile`

### Phase2: install all the required plugins of this experiment   
In order to reduce the time for plugins installation. We provided a way to install the required plugins automatically. (realised by copy the .jpi files into the 'plugin' folder of $JENKINS_HOME)
1. jump into the folder jenkinsServer folder and execute:  
`vagrant provision --provision-with installPlugins`
2. restart the vagrant box by execute:  
`vagrant reload`
3. run Jenkins server:
`vagrant provision --provision-with runJenkins`

### Phase3: create a job to run unit test
1. create a Jenkins job: Job2
2. clone workspace from Job1
3. execute Maven goals in Job2:
`clean install`
4. realize that Job2 can be automatically triggered by Job1

### phase4: auto trigger job2 when job1 finished successfully

### phase5: create a view of build pipeline

### phase6: auto trigger when new commit arrived

### phase7: archive & download for targets, and log review

### phase8: employ the parameters & built-in variables to do the versioning for each commit
