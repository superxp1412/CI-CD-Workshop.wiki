# CI/CD Workshop Guide

## Environment Preparation（10 mins）
1. Enter the folder "CI/CD workshop"

2. add box
> vagrant box add jenkinsServer.box --name jenkinsServer

3. run jenkinsServer
> cd ./jenkinsServer
> vagrant up
> vagrant provision --provision-with runJenkins

4. open browser to verify the service is running
> visit http://localhost:8080

5. **optional:** install provisioned plugins
> vagrant provision --provision-with installPlugins


## Experiment Target (5 mins)
**Build a pipeline with two Jenkins Jobs for the example project**
* Repository:
	* https://github.com/superxp1412/ciExample.git
* Functions for Job1:
	* checkout the latest code from the given git repository
	* execute maven task: compile
	* trigger Job2 automatically when successfully executed
	* pass the build number as parameters to Job2
	* auto start build when new commits arrive
* Functions for Job2:
	* clone workspace from job1
	* execute maven task: clean install
	* archive the target built packages
	* change the version of the project based on build pipeline number before build
* Functions for Build Pipeline View:
	* be able to view the two jobs intuitively
	* be able to trigger the build manually
	* be able to view the console output of each job
* Additional practices:
	* download the target packages of last two builds from Jenkins



## Steps
### Phase1: create a job(Job1) to build
1. create a Jenkins job: Job1
2. git plugin install
3. use git plugin to checkout the code from:
> https://github.com/superxp1412/ciExample.git
4. set Maven applications in Jenkins
5. execute Maven goals in Job1:
> clean compile

### Phase2: create a job to run unit test
1. create a Jenkins job: Job2
2. clone workspace from Job1
3. run unit test
4. trigger job2 by job1

### phase3: auto trigger job2 after job1

### phase4: create a view of build pipeline

### phase5: auto trigger when new commit arrived

### phase6: archive & download for targets, and log review

### phase7: employ the parameters & built-in variables to do the versioning for each commit

## Retro:
1. What are best practices did we used in the experiment.
2. 发金数据连接，效果反馈

## FAQ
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
>
			<dependency>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>versions-maven-plugin</artifactId>
            <version>2.2</version>
        </dependency>
2. execute maven goal to assign new version:
>
	mvn versions:set -DnewVersion={{version_number_placeholder}}

3. commit version(clear backup files for versioning):
>
	mvn versions:commit
