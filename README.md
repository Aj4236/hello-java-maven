# hello-java-maven

## Overview
This is a simple **Java “Hello World”** project built with **Maven** and integrated with **Jenkins** for CI/CD demonstration.  
The project demonstrates a basic **Continuous Integration pipeline**, where Jenkins builds the project automatically using Maven.

## Project Structure
hello-java-maven/
├─ pom.xml
└─ src/
└─ main/
└─ java/
└─ com/
└─ example/
└─ HelloWorld.java


- **HelloWorld.java**: Prints `Hello, Jenkins + Maven!`
- **pom.xml**: Maven configuration file specifying project details and Java version.

---

## Tools Used
- **Jenkins** (running in Docker)
- **Maven 3.8.6**
- **Java JDK 8**
- **Git** (optional, for source code version control)

---

## Jenkins Job Configuration
1. **Global Tool Configuration**
   - Added **JDK 1.8**
   - Added **Maven 3.8.6** (auto-install)
2. **Freestyle Job**
   - Name: `hello-java-maven`
   - Source Code Management: `None` (or Git repo)
   - Build Step: `Invoke top-level Maven targets`
     - Root POM: `pom.xml`
     - Goals: `clean package`
     - Maven Version: `Maven3`
3. **Build Output**
   - Successful build generates JAR:  
     `target/hello-1.0.jar`
   - Console output ends with:  
     `[INFO] BUILD SUCCESS`

---

## How to Run Locally
1. Clone the repository:
git clone https://github.com/<your-username>/hello-java-maven.git
Build the project with Maven:

cd hello-java-maven
mvn clean package
Run the JAR:

java -cp target/hello-1.0.jar com.example.HelloWorld
Output:

Hello, Jenkins + Maven!
Notes
This project is intended for learning CI/CD with Jenkins and Maven.

Jenkins is configured to run builds automatically when code is updated in GitHub (if webhook is enabled).

Author
Ashok Jangid
