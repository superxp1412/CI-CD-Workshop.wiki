# CI/CD Workshop Guide
-----
## Environment Preparation（10 mins）
1. Enter the folder "CI/CD workshop"

2. add box
>vagrant box add jenkinsServer.box --name jenkinsServer

3. run jenkinsServer
>cd ./jenkinsServer
vagrant up
vagrant provision --provision-with runJenkins

4. open browser to verify the service is running
>visit http://localhost:8080

5. **optional:** install provisioned plugins
>vagrant provision --provision-with installPlugins