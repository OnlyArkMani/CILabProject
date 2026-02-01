DOCUMENTATION

Project Title: Continuous Integration Pipeline using Jenkins

Student Name: Ark Mani

Enrollment Number: 23FE10CSE00793

1\. INSTALLATION GUIDE

This section describes the complete installation and configuration steps required to set up the Continuous Integration environment.

1.1 System Requirements

Hardware Requirements

• Minimum 4 GB RAM (8 GB recommended)

• At least 20 GB free disk space

• Stable internet connection

Software Requirements

• Operating System: Windows / Linux / macOS

• Java Development Kit (JDK 11 or above)

• Git Version Control System

• Jenkins Automation Server

• Web Browser

• Build tools such as Maven / Gradle / npm

1.2 Installing Java (JDK)

Steps

Download JDK from Oracle or OpenJDK.

Install JDK.

Set environment variables.

Windows Environment Variables

JAVA\_HOME = C:\\Program Files\\Java\\jdk-17

Add to PATH:

C:\\Program Files\\Java\\jdk-17\\bin

Verification Command

java -version



Expected Output

Java version information confirming successful installation.

1.3 Installing Git

Steps

Download Git from https://git-scm.com

Install with default options.

Verification Command

git --version



1.4 Installing Jenkins

Steps

Download Jenkins LTS version.

Install Jenkins as a service.

Start Jenkins service.

Open browser and access

http://localhost:8080



Unlock Jenkins

C:\\ProgramData\\Jenkins\\.jenkins\\secrets\\initialAdminPassword



Copy the password and paste it into the Jenkins UI.

1.5 Jenkins Plugin Installation

Install plugins from Manage Jenkins → Plugin Manager.

Required Plugins

• Git Plugin

• Pipeline Plugin

• Maven Integration Plugin

• Email Extension Plugin

1.6 Global Tool Configuration (With Code)

Configure tools in Jenkins → Global Tool Configuration.

Java Configuration

Name: JDK17

JAVA\_HOME:

C:\\Program Files\\Java\\jdk-17



Git Configuration

git.exe





2\. USER MANUAL

This section explains how users interact with the CI system.

2.1 User Roles

Administrator

• Manages Jenkins and plugins

• Configures credentials

• Maintains infrastructure

Developer

• Writes and commits code

• Fixes build and test failures

Tester

• Writes automated tests

• Reviews test reports



2.2 Using the CI Pipeline (With Commands)

Step 1: Clone Repository

git clone https://github.com/username/project.git

cd project



Step 2: Make Code Changes and Commit

git status

git add .

git commit -m "Added new feature"

git push origin main



Step 3: Automatic Build Trigger

Once code is pushed, Jenkins automatically triggers the pipeline.



2.3 Sample Jenkins Pipeline Code (Jenkinsfile)

pipeline {

&nbsp;   agent any



&nbsp;   stages {

&nbsp;       stage('Checkout') {

&nbsp;           steps {

&nbsp;               git 'https://github.com/username/project.git'

&nbsp;           }

&nbsp;       }



&nbsp;       stage('Build') {

&nbsp;           steps {

&nbsp;               sh 'mvn clean compile'

&nbsp;           }

&nbsp;       }



&nbsp;       stage('Test') {

&nbsp;           steps {

&nbsp;               sh 'mvn test'

&nbsp;           }

&nbsp;       }



&nbsp;       stage('Package') {

&nbsp;           steps {

&nbsp;               sh 'mvn package'

&nbsp;           }

&nbsp;       }

&nbsp;   }



&nbsp;   post {

&nbsp;       success {

&nbsp;           echo 'Build Successful'

&nbsp;       }

&nbsp;       failure {

&nbsp;           echo 'Build Failed'

&nbsp;       }

&nbsp;   }

}



This pipeline automatically checks out code, builds the project, runs tests, and packages the application.



2.4 Viewing Build Results

Users can view:

• Console Output

• Test Reports

• Build Artifacts

From Jenkins Dashboard → Job → Build Number.



3\. TROUBLESHOOTING GUIDE (WITH COMMANDS)

3.1 Jenkins Not Starting

Check Jenkins Service

net start jenkins



Check Java

java -version



Change Jenkins Port

Edit file

jenkins.xml



Change port from 8080 to 9090 if required.



3.2 Git Repository Not Cloning

Test Git Access

git ls-remote https://github.com/username/project.git



Add Credentials in Jenkins

Manage Jenkins → Credentials → Add Username/Token.



3.3 Build Failure (Maven Example)

Error Example

\[ERROR] Compilation failure



Solution

mvn clean install



Fix compilation errors locally before pushing.



3.4 Test Failure Example

Run Tests Locally

mvn test



Fix failing test cases before committing code.



3.5 Slow Build Performance

Enable Parallel Builds

Modify Jenkinsfile

stage('Test') {

&nbsp;   parallel {

&nbsp;       stage('Unit Tests') {

&nbsp;           steps {

&nbsp;               sh 'mvn test'

&nbsp;           }

&nbsp;       }

&nbsp;   }

}





4\. MAINTENANCE AND BEST PRACTICES

• Use version-controlled Jenkinsfile

• Keep builds fast

• Write reliable automated tests

• Secure credentials

• Take Jenkins backups

Backup Command

cp -r ~/.jenkins /backup/jenkins\_backup





5\. CONCLUSION

Including proper installation steps, user workflow explanations, troubleshooting methods, and real configuration code ensures that the Continuous Integration system is not only theoretically correct but also practically implemented. The provided commands and pipeline scripts demonstrate a real-world CI setup that improves software quality, reduces errors, and accelerates development.





