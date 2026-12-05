# Assignment 2: Jenkins Installation and GitHub Integration

## Aim
To install Jenkins, create a Freestyle Job, integrate Jenkins with a Git repository, trigger builds manually and automatically, and analyze build results.

## Software Requirements
- Windows 11
- Java JDK 25
- Jenkins LTS
- Git
- GitHub account
- VS Code

## A) Install Jenkins and Create a Freestyle Job

### Procedure
1. Installed Java JDK 25.
2. Installed Jenkins LTS on Windows.
3. Opened Jenkins at `http://localhost:8080`.
4. Unlocked Jenkins using the initial administrator password.
5. Installed suggested plugins.
6. Created an administrator account.
7. Created a Freestyle Project named `My-First-Jenkins-Job`.
8. Added a Windows batch build step.

### Build Commands
```bat
echo Hello! My first Jenkins build is successful.
echo I am learning DevOps.
```

9. Saved the configuration.
10. Clicked Build Now.
11. Verified the successful result in Console Output.

## B) Integrate Jenkins with GitHub and Trigger Builds Manually

### Repository URL
`https://github.com/Chetan-20-coder/DevOps-Practicals.git`

### Procedure
1. Opened the Freestyle Job configuration.
2. Selected Git under Source Code Management.
3. Entered the GitHub repository URL.
4. Kept Credentials as `- none -` because the repository is public.
5. Set the branch specifier to `*/main`.
6. Kept Repository Browser as `(Auto)`.
7. Saved the configuration.
8. Clicked Build Now.
9. Verified Git checkout and build success in Console Output.

## D) Configure Automatic Build Triggers and Analyze Build Results

### Poll SCM Configuration
Selected Poll SCM under Build Triggers and entered:

```text
H/5 * * * *
```

This checks the Git repository approximately every five minutes.

### Testing Procedure
1. Modified the README file in VS Code.
2. Staged the changes using `git add`.
3. Committed the changes using `git commit`.
4. Pushed the changes using `git push origin main`.
5. Waited for Jenkins to detect the new commit.
6. Verified that a new build started automatically.

### Build Results
- SUCCESS: Build completed successfully.
- FAILURE: Build failed.
- UNSTABLE: Build completed with some failed checks.
- ABORTED: Build was stopped.

## Result
Successfully installed Jenkins, created a Freestyle Job, integrated it with GitHub, triggered manual builds, configured Poll SCM, and verified automatic build triggering.

## Conclusion
Jenkins automates software development tasks and helps implement Continuous Integration and Continuous Delivery.
