# Partie 1 - Spring 4

### Step 1 : nouveau projet Maven + Spring IO
* Créer un nouveau projet avec uniquement un pom.xml au rempli au minimum

`<project xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://maven.apache.org/POM/4.0.0"`
         `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">`

    <modelVersion>4.0.0</modelVersion>
    <groupId>fr.valtech.sample</groupId>
    <artifactId>angularspring</artifactId>
    <packaging>war</packaging>
    <version>1.0-SNAPSHOT</version>
    <name>Webapp with Spring and AngularJS</name>
`</project>`

* Compiler + Encoding :

`<properties>`
        `<maven.compiler.source>1.8</maven.compiler.source>`
        `<maven.compiler.target>1.8</maven.compiler.target>`
        `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`
`</properties>`

* Spring IO : brings together the core Spring APIs into a cohesive platform for modern applications. It provides versions of numerous projects in the Spring portfolio along with their dependencies that are tested and known to work together. (voir http://docs.spring.io/platform/docs/1.1.1.RELEASE/reference/htmlsingle/)

* Ajouter dans la section `dependencyManagement` :

`<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.spring.platform</groupId>
            <artifactId>platform-bom</artifactId>
            <version>1.1.1.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>`