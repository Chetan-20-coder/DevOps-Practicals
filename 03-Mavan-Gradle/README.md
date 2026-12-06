# Assignment 3: Build Automation Using Maven and Jenkins

## 1. Aim
To understand and implement build automation using Maven and integrate it with Jenkins.

## 2. Objectives
- Understand Maven build automation.
- Create a Java project using Maven.
- Compile and test Java source code.
- Package the application into a JAR file.
- Integrate Maven with Jenkins.
- Execute automated builds using Jenkins.

## 3. Theory

### What is Maven?
Apache Maven is a build automation tool mainly used for Java projects. It helps developers compile source code, manage dependencies, execute tests and package applications.

### What is Jenkins?
Jenkins is an open-source automation server used for Continuous Integration and Continuous Delivery (CI/CD). It automates software building and testing.

### What is pom.xml?
POM stands for Project Object Model. It is the main configuration file of a Maven project. It contains project information, dependencies and build configuration.

### Maven Build Lifecycle
1. Validate – Checks whether the project is correct.
2. Compile – Compiles Java source code.
3. Test – Executes unit tests.
4. Package – Creates a JAR or WAR file.
5. Install – Stores the generated package in the local Maven repository.

## 4. Software Requirements
- Windows 11
- Java JDK 25
- Apache Maven 3.9.16
- Jenkins
- Git and GitHub
- Visual Studio Code

## 5. Procedure

1. Installed and configured Java JDK.
2. Installed Apache Maven and configured its environment variables.
3. Verified Maven installation using `mvn -version`.
4. Created a Java project using the Maven archetype generator.
5. Configured project information and dependencies in `pom.xml`.
6. Compiled the project using `mvn compile`.
7. Executed unit tests using `mvn test`.
8. Packaged the project using `mvn package`.
9. Generated the JAR file `hello-maven-1.0-SNAPSHOT.jar`.
10. Executed `mvn clean install` successfully.
11. Created a Freestyle project named `Maven-Build-Job` in Jenkins.
12. Integrated Jenkins with the GitHub repository.
13. Configured Jenkins to execute the Maven build command.
14. Triggered the Jenkins job and verified the successful build.

## 6. Important Maven Commands

| Command | Description |
|---|---|
| `mvn -version` | Checks Maven installation |
| `mvn validate` | Validates the project |
| `mvn compile` | Compiles Java source code |
| `mvn test` | Runs unit tests |
| `mvn package` | Creates the JAR file |
| `mvn clean` | Removes generated build files |
| `mvn install` | Installs the package locally |
| `mvn clean install` | Performs a clean build and installs the package |

## 7. Jenkins Configuration

- Job Name: Maven-Build-Job
- Project Type: Freestyle Project
- Source Code Management: Git
- Repository: https://github.com/Chetan-20-coder/DevOps-Practicals.git
- Branch: main
- Build Step: Execute Windows batch command
- Build Command: `mvn clean install`

## 8. Result

Successfully created a Java Maven project, compiled the source code, executed unit tests, generated the JAR file and integrated Maven with Jenkins.

The Jenkins Maven build completed successfully with the status **BUILD SUCCESS**.

## 9. Conclusion

Successfully implemented Maven build automation and integrated it with Jenkins. Understood how Jenkins automates the Maven build process using a GitHub repository.
