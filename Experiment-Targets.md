## Experiment Targets (5 mins)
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