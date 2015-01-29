## Partie 1 - Spring 4

### Step 1 : nouveau projet Maven
* Créer un nouveau projet avec uniquement un pom.xml au rempli au minimum

    <project xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://maven.apache.org/POM/4.0.0"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

        <modelVersion>4.0.0</modelVersion>
        <groupId>fr.valtech.sample</groupId>
        <artifactId>angularspring</artifactId>
        <packaging>war</packaging>
        <version>1.0-SNAPSHOT</version>
        <name>Webapp with Spring and AngularJS</name>
    </project>

* Compiler / Encoding :

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

### Step 2 : Spring IO
* Aller voir la doc : http://docs.spring.io/platform/docs/1.1.1.RELEASE/reference/htmlsingle/
* Spring IO : brings together the core Spring APIs into a cohesive platform for modern applications. It provides versions of numerous projects in the Spring portfolio along with their dependencies that are tested and known to work together.
* Ajouter dans la section dependencyManagement :

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>io.spring.platform</groupId>
                <artifactId>platform-bom</artifactId>
                <version>1.1.1.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

### Step 3 : Log
* Ajouter la dépendance vers logback et le bridge depuis JCL
* Ajouter dans le dossier src/main/resources un fichier logback.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <Pattern>%d{DD-MM-YYYY HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg %n
            </Pattern>
        </encoder>
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>TRACE</level>
        </filter>
    </appender>

    <root>
        <level value="INFO"/>
        <appender-ref ref="CONSOLE"/>
    </root>
    </configuration>

* Ajouter la dépendance vers JUnit
* Faire un simple test pour valider que le Logger fonctionne

### Step 4 : Log Post Processor
* Pour éviter d'écrire la ligne Logger logger = LoggerFactory.getLogger() dans chaque classe, nous allons créer un post processor String qui va initialiser le logger dans chaque bean
* Créer une annotation @Log
* Créer une classe dérivant de BeanPotProcessor

### Step 5 : JavaConfig

* Nous allons écrire l'équivalent en Java du fichier web.xml : aller voir la documentation de la classe `WebApplicationInitializer`
* Ecrire la classe ApplicationInitializer
* Ajouter les classes de configuration ApplicationConfig et LogConfig avec @Configuration

### Step 6 : WAR plugin

* Si on lance un mvn install, une erreur est lancée par le plugin WAR qui cherche un fichier web.xml
* Utiliser le plugin maven-war-plugin en version 2.5
* Spécifier dans la configuration `<failOnMissingWebXml>false</failOnMissingWebXml>`

### Step 7 : Controller REST

* Ajouter un simple controller REST avec une méthode en GET (classe annotée avec @RestController)
* Ajouter la configuration Java avec @EnableWebMvc
* Ajouter la plugin jetty dans le pom.xml
* Lancer un mvn jetty:run dans la console ou dans l'IDE
* Tester le controller dans le navigateur

### Step 8 : JSON

* Ajouter la dépendance vers jackson-databind
* Créer une classe UserView
* Créer une méthode accessible en GET dans le controlleur retournant un UserView
* Tester dans le navigateur

### Step 9 : Refactoring ApplicationInitializer
* Refactorer la classe avec `AbstractAnnotationConfigDispatcherServletInitializer`

### Step 10 : TEST des controlleurs REST

* Ajouter les dépendances vers mockito-core et json-path
* Aller voir le tutorial à cette page :
http://www.petrikainulainen.net/programming/spring-framework/unit-testing-of-spring-mvc-controllers-configuration#appcontext-config
* Créer un test du controller avec MockMvc
* Documentation sur JSONPATH : http://goessner.net/articles/JsonPath/

### Step 11 :

* Créer le test pour un service REST "/users" qui renvoie une liste de UserView
* Mocker le service UserService avec @Mock
* Ajouter la dépendance vers hamcrest-all

