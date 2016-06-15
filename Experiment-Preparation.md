## Environment Preparation（10 mins）
1. Enter the folder "jenkinsServer"  
`cd ./jenkinsServer`

2. add box  
`vagrant box add jenkinsServer.box --name jenkinsServer`

3. run jenkinsServer  
`vagrant up`  
`vagrant provision --provision-with runJenkins`

4. open browser to verify the service is running
> visit http://localhost:8080

5. **optional:** install provisioned plugins
`vagrant provision --provision-with installPlugins`