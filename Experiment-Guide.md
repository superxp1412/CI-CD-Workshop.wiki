# CI/CD Workshop Guide
[create an anchor](Experiment-Guide#FAQ)
## Environment Preparation（10 mins）
1. Enter the folder "CI/CD workshop"

2. add box
`vagrant box add jenkinsServer.box --name jenkinsServer`

3. run jenkinsServer
`cd ./jenkinsServer`
`vagrant up`
`vagrant provision --provision-with runJenkins`

4. open browser to verify the service is running
> visit http://localhost:8080

5. **optional:** install provisioned plugins
>	vagrant provision --provision-with installPlugins


## Experiment Target (5 mins)
**Build a pipeline with two Jenkins Jobs for the example project**
* Repository of target project:
	* https://github.com/superxp1412/ciExample.git
* Functions of Job1:
	* checkout the latest code from the given git repository
	* execute maven task: compile
	* trigger Job2 automatically when successfully executed
	* pass the build number as parameters to Job2
	* auto start build when new commits arrive
* Functions of Job2:
	* clone workspace from job1
	* execute maven task: clean install
	* archive the target built packages
	* change the version of the project based on build pipeline number before build
* Functions of Build Pipeline View:
	* be able to view the two jobs intuitively
	* be able to trigger the build manually
	* be able to view the console output of each job
* Additional requirements:
	* download the target packages of last two builds from Jenkins
	* version & archive every commit as a deployable package with "build number"


## Steps
### Phase1: create a job(Job1) to compile code
1. create a Jenkins job: Job1
2. git plugin install (git plugin)
3. use git plugin to checkout the code from:
> https://github.com/superxp1412/ciExample.git
4. initialize Maven settings in Jenkins
5. execute Maven goals in Job1:
`clean compile`

### Phase2: install all the required plugins of this experiment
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
>	clean install
4. realize that Job2 can be automatically triggered by Job1

### phase4: auto trigger job2 when job1 finished successfully

### phase5: create a view of build pipeline

### phase6: auto trigger when new commit arrived

### phase7: archive & download for targets, and log review

### phase8: employ the parameters & built-in variables to do the versioning for each commit

## FAQ<a href="#FAQ">FAQ</a>
### How to set the Maven applications in Jenkins?
1. Navigate to **jenkins->Manage Jenkins->Configure System->Maven->Maven installations**
2. Give a Name for this maven
2. configure MAVEN_HOME to be **/home/vagrant/apache-maven-3.3.9**

### How to install plugins
1. Navigate to **jenkins->Manage Jenkins->Manage Plugins->Available**
2. Input a plugin name in the Filter(right-up corner)
3. Select the plugins to be installed
2. Click "Install without restart" or "Download now and install after restart"


### How to Clone Workspace from upstream job?
1. define the files to be archived in "Post-build Actions"
 section of upstream jobs.
2. configure the clone from other jobs in the "Source Code Management"
 section of downstream jobs.

### How to create a Build Pipeline View?
[snapshot]

## How to use versions-maven-plugin to change version of maven project
1. add the dependency in Pom file:
			<dependency>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>versions-maven-plugin</artifactId>
            <version>2.2</version>
        </dependency>
2. execute maven goal to assign new version:
`versions:set -DnewVersion={{version_number_placeholder}}`

3. execute maven goal to commit version(clear backup files for versioning):
`versions:commit`

## Retro:
1. What are best practices did we used in the experiment?
