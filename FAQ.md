## FAQ
### How to set the Maven applications in Jenkins?
1. Navigate to **jenkins->Manage Jenkins->Configure System->Maven->Maven installations**
2. Give a Name for this maven
2. configure MAVEN_HOME to be **/home/vagrant/apache-maven-3.3.9**
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/mavenInstall_step1.png|alt=first]]
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/mavenInstall_step2.png|alt=second]]

### How to install plugins
1. Navigate to **jenkins->Manage Jenkins->Manage Plugins->Available**
2. Input a plugin name in the Filter(right-up corner)
3. Select the plugins to be installed
2. Click "Install without restart" or "Download now and install after restart"
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/enterPluginManagement.png|alt=first]]
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/pluginInstall.png|alt=second]]

### How to Clone Workspace from upstream job?
1. define the files to be archived in "Post-build Actions"
 section of upstream jobs.
2. configure the clone from other jobs in the "Source Code Management"
 section of downstream jobs.

### How to create a Build Pipeline View?
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/buildPipeline_step1.png|alt=first]]
[[https://github.com/superxp1412/ciExample/blob/master/Docs/images/buildPipeline_step2.png|alt=second]]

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