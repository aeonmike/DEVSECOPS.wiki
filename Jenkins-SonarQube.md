# SonarQube Integration With Jenkins

To integrate SonarQube with Jenkins follow the below-mentioned steps:-

```
1)Install the plugin
1) log in to Jenkins
2)Go to Plugin Manager
3)Install the Plugin “SonarQube Scanner”
``````

## SonarQube Plugin For Jenkins


Create a Jenkins freestyle project

```
Go To New item–>Select Freestyle project–>General–>Select Git as Source code management
```

Provide your Git repo in the URL section. Add a branch to build. For example, specify */master if you want to build a master branch or */main as per recent changes in the Git master branch renamed as main.

## Source code management git

Scroll down and navigate to Build environment. Select Prepare SonarQube Scanner environment checkbox. Provide the authentication token which was generated for the SonarQube sample project.

## SonarQube Scanner

Go to the build steps and provide Goals under the Goals section. Ensure that the correct Maven version is provided in the Maven Version section.

# Sonar Goals

## Configure Jenkins

```
Go to Jenkins Dashboard–>Open Manage Jenkins–>Configure System–>Jenkins location
```

Fetch your machine’s IP address and configure Jenkins URL with the IP address in the Jenkins URL section.

# Jenkins Location Configuration

## Configure SonarQube Environment

Add a name to your Sonarqube server and provide the Sonar server URL. Add the authentication token which was generated at the Sonar server.

SonarQube With Jenkins 
Click Apply and Save.

## Configure Post-build action

This step is optional. If you want after the successful execution of the build, an HTML report to get published then you can refer to this article to configure post-build actions.

Now Jenkins freestyle job is configured to execute and generate the Sonar Report.

## Execution And Sonar Report

```
1)Start the local sonar server on your machine at port 9090.
2)Go to the configured project and Build the Project in Jenkins.
3)Observe the console output.
```

Once the build is successful, the Sonar dashboard is updated with the latest results.

## SonarQube Jenkins Integration

Navigate to the sonar dashboard and analyze the results.

## SonarQube Analysis

Tip: If Jenkins build fails due to an access issue to the Sonar analysis report. Then in the goals section of Jenkins build steps, define the goal along with the project key and token :

```
clean verify sonar:sonar 
  -Dsonar.projectKey=Your Project key
  -Dsonar.host.url=http://localhost:9000 
  -Dsonar.login=Your Token
```

By using SonarQube we can improve the code quality and reliability of our application.