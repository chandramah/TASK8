
Java Maven Jenkins Build

## 📌 Project Overview

This project demonstrates building and running a **Java application** using **Maven** inside a **Jenkins container** running on Docker.
It covers:

* Correct Maven folder structure
* Configuring `pom.xml` for compilation and runnable JAR
* Resolving Jenkins/Docker file permission issues
* Building & running the JAR from Jenkins

---

## 🗂 Project Structure

Maven requires a specific folder structure:

```
TASK8/
 ├── pom.xml
 └── src/
      └── main/
           └── java/
                └── HelloWorld.java
```

Why?

* Maven expects **Java source code** in `src/main/java` and optional tests in `src/test/java`.
* Placing `.java` files elsewhere causes Maven to **skip compilation** or fail.

---

## 📝 pom.xml
Here we modified this xml file because Difference 1: 
The <maven-jar-plugin> section is missing entirely in this XML.
That means this project won’t package a runnable JAR.

Final working `pom.xml`:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>

    <build>
        <plugins>
            <!-- Compile Java -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>

            <!-- Package Runnable JAR -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.4.1</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>HelloWorld</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 🐞 Errors Faced & Fixes

### **1. No sources to compile**

**Cause:** Java file was directly in `TASK8/` instead of `src/main/java/`.
**Fix:** Created correct Maven structure:

```sh
mkdir -p TASK8/src/main/java
mv helloworld.java TASK8/src/main/java/HelloWorld.java
```

---

### **2. Permission denied when Maven tries to create `target/`**

**Cause:** Files copied into Jenkins container were owned by `root`. Jenkins runs as `jenkins` user.
**Fix:** Change ownership:

```sh
docker exec -it jenkins-task2 chown -R jenkins:jenkins /var/jenkins_home/workspace/java-maven-job
```

---

### **3. `no main manifest attribute` when running JAR**

**Cause:** `pom.xml` missing `maven-jar-plugin` with `mainClass`.
**Fix:** Added `maven-jar-plugin` section to `pom.xml`.

---

### **4. Malformed POM: Expected root element 'project'**

**Cause:** Accidentally overwrote `pom.xml` with only `<build>` section.
**Fix:** Restored full XML with `<project>` root and all metadata

---

## 🔧 Commands Used

### **1. Start Jenkins container (with root for file permissions)**

```sh
docker stop jenkins-task2
docker rm jenkins-task2
docker run -d --name jenkins-task2 -p 9090:8080 -p 50000:50000 \
    -u root -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

### **2. Clear old workspace**

```sh
docker exec -it jenkins-task2 rm -rf /var/jenkins_home/workspace/java-maven-job/*
```

### **3. Copy project into Jenkins workspace**

```sh
docker cp TASK8/. jenkins-task2:/var/jenkins_home/workspace/java-maven-job
```

### **4. Fix permissions**

```sh
docker exec -it jenkins-task2 chown -R jenkins:jenkins /var/jenkins_home/workspace/java-maven-job
```

### **5. Build from Jenkins UI**

* Job Type: **Freestyle Project**
* Build Step: **Invoke top-level Maven targets**
* Goals: `clean package`

### **6. Run the JAR**

```sh
docker exec -it jenkins-task2 java -jar /var/jenkins_home/workspace/java-maven-job/target/hello-1.0.jar
```

**Output:**

```
Hello, Jenkins + Maven!
```

---

## ✅ Final Result

* Jenkins successfully compiles and packages Java code with Maven.
* Errors resolved with correct structure, POM configuration, and file permissions.
* JAR runs directly from the Jenkins container.
   
