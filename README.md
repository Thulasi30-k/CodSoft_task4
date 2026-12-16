### CI/CD Pipeline Using GitHub Actions
## Project Overview
This project demonstrates how to create a CI/CD pipeline using GitHub Actions to automate the build and testing process of a Java web application.
The workflow is configured to run automatically when code is pushed to GitHub or when a pull request is created.
The application is built using Maven and packaged as a WAR file for deployment on Apache Tomcat.
## Technologies Used
- Git and GitHub
- GitHub Actions
- Java
- Maven
- Apache Tomcat
- Docker
- AWS EC2
- Linux
## Project Structure
text
CodSoft_task4/
│
├── .github/
│   └── workflows/
│       └── maven-ci-cd.yml
│
├── pom.xml
├── Dockerfile
├── tomcat-users.xml
├── script.js
├── styles.css
│
└── README.md
## Project Objectives
- Create an automated CI/CD pipeline using GitHub Actions.
- Configure workflows to build and test the application.
- Trigger workflows on code pushes and pull requests.
- Monitor workflow execution through GitHub Actions.
- Identify and resolve pipeline failures.
- Build and package the application using Maven.
- Deploy the application to AWS EC2.
## CI/CD Workflow
The GitHub Actions workflow performs the following steps:
1. **Code Checkout:** Downloads the latest source code from GitHub.
2. **Java Setup:** Configures the required Java environment.
3. **Maven Build:** Builds the application using Maven.
4. **Testing:** Executes the available Maven tests.
5. **Verification:** Checks whether the build and verification process completes successfully.
6. **Artifact Generation:** Generates the application package.

## AWS EC2 Deployment
The application was manually deployed to an AWS EC2 instance.
Deployment activities included:
- Launching an EC2 instance.
- Configuring the Linux environment.
- Setting up the application deployment environment.
- Deploying the Java WAR application using Apache Tomcat.
- Checking application accessibility.
## How to Run the Project
### Prerequisites
- Java JDK
- Apache Maven
- Git
- Docker (if using the Docker configuration)
### Step 1: Clone the Repository
git clone https://github.com/Thulasi30-k/CodSoft_task4.git
### Step 2: Open the Project
cd CodSoft_task4
### Step 3: Build the Application
mvn clean package
### Step 4: Run Tests and Verification
mvn clean verify
### Step 5: Check the Build Output
After a successful Maven build, check the `target` directory for the generated WAR file.
## Monitoring GitHub Actions
1. Open the GitHub repository.
2. Navigate to the Actions tab.
3. Select the Maven CI/CD workflow.
4. Open a workflow run.
5. Check the build and test results.
6. Review logs to identify and resolve failures.
## Learning Outcomes
Through this project, I gained practical knowledge of:
- CI/CD pipeline concepts.
- GitHub Actions automation.
- Java application builds using Maven.
- Build and test automation.
- Monitoring workflow execution.
- Basic Docker configuration.
- Deploying web applications on AWS EC2.

---

**Project completed as part of the CodSoft Internship Task 4.**
