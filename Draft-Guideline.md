**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Provisional guideline to myequivalents software](#provisional-guideline-to-myequivalents-software)
	- [Intro](#intro)
	- [Current Status](#current-status)
	- [Architecture](#architecture)
	- [Building the Software](#building-the-software)
		- [Database Profiles](#database-profiles)
	- [Programmatic Access: The Core Module](#programmatic-access:-the-core-module)
		- [Linking via Maven](#linking-via-maven)
		- [Linking as a .jar](#linking-as-a-jar)
		- [Using the Managers](#using-the-managers)
	- [The Command Line Access](#the-command-line-access)
		- [Building the command line binary](#building-the-command-line-binary)
		- [Syntax](#syntax)
		- [Usage examples](#usage-examples)
	- [The Web Service Interface](#the-web-service-interface)
		- [Preparing the web service](#preparing-the-web-service)
		- [Setting up into an application server, Tomcat](#setting-up-into-an-application-server-tomcat)
		- [Setting up into an application server, non Tomcat](#setting-up-into-an-application-server-non-tomcat)
	- [The web service client](#the-web-service-client)

#Provisional guideline to myequivalents software

This guide documents the current version of myequivalents. We expect to change and extend the code, so you should expect changes in these instructions too.


##Intro
myequivalents is a system to manage cross-references between entities that can be identified by pairs composed of a service name (e.g., EBI's ArrayExpress, Wikipedia) and an accession (e.g., E-MEXP-2514, Barack_Obama). For those familiar with the Semantic Web, we plan to support identification of entities via URIs and the owl:sameAs property. For those who already know MIRAM and identifiers.org, myequivalents is more general than them and we plan to support these services in future.

**Please, see [this presentation](http://bar.ebi.ac.uk:8080/trac/attachment/wiki/ESD/XRefs/myequivalents_pres_20120626.pdf) before reading this guide.**


##Current Status
With respect to the slides mentioned above, at the moment the software has these limitations:
* only a basic service is implemented, only mappings that are explicitly stored can be fetched back, there is no code that implements closure over service collections. Nor is the MIRAM support available yet.
* the web service implements only methods to access existing mappings. Storing new mappings or service-related information can only be done via command line or programmatically and only if one has access to the relational database that backs the myequivalents service (see below for a description of the different component types available). The idea is that, for the time being, mapping storage is something restricted to a single organization or to a few people, while accessing existing mappings is someone that can be made accessible to a wider user base. For instance, this is a typical scenario if your organisation has to maintain a cross-reference service.  


##Architecture
The myequivalents system is based mainly on Java and the Maven build system. The sources have currently the following Maven modules.
* the root level [myequivalents](http://github.com/EBIBioSamples/myequivalents). As usually, this contains a POM with general definitions, including database profiles that affect the relational database where myequivalents data are stored. The root level contains all the modules listed below as well.
* [myequivalents-core](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-core), this contains an object model of the whole system, corresponding to what it is described in the slides above, including JPA-based mappings of classes from such model to a relational database and other code to manage such mappings (such as DAOs). The core project contains also high-level managers (the [managers](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-core/src/main/java/uk/ac/ebi/fg/myequivalents/managers) package), that allows you to access myequivalents functionality, without having to worry much about the storage aspect.
* [myequivalents-cmdline](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-cmdline), this Maven module builds up a command line package, which can be installed by just unzipping a compressed archive and configured by providing database connection parameters in a configuration file. Both the programmatic access mode and the command line mode imply that you do have access to the relational database that backs myequivalents.
* [myequivalents-web](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-web), this implements a REST, XML-based web service, which makes it possible to access the myequivalents functionality via the HTTP protocol and without the need to access the backing database. This module contains the server side. As noted above, for the moment only functionality for fetching entity mappings is available in web service mode. 
* [myequivalents-wscli](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-wscli), this is a client for the web service. If you work with Java, this module gives you a high-level API, which is easier to use than building HTTP requests and parsing the XML that is send back. Moreover, since both the server and the client side are based on [Jersey](http://jersey.java.net/), accessing the web service via this client is likely less error-prone than accessing it via lower-level code.

In the following sections we give details on how to use the above components.


##Building the Software
As said above, the software is based on Java and Maven. You can build it from scratch the following way.
* Clone the [myequivalents github repository] (http://github.com/EBIBioSamples/myequivalents)
* cd to the root level and issue 'mvn install'. Add the -P<profile-name> option to set up a suitable database (see below).

The command line package will be available as a zip into myequivalents/target, the web service client will be available as a jar in myequivalents-wscli/target, the web service will be available as a war file in myequivalents-web/target.

###Database Profiles
There are two types of Maven profiles defined (and definable) in the root POM that affect the building process.

Profiles named test.* are database configurations used for JUnit tests (or other types of tests). Usually these configuration are not included on the main build of a module (e.g., a .jar or a .war). 

Profiles named differently than that may affect a main build. For example, if you issue: 
`mvn -Ptest.hsql, oracle_test test` all the JUnit tests will be run against a volatile in-memory database, while modules like the command line will be shipped with a default hibernate.properties that points at the EBI test database. 


##Programmatic Access: The Core Module
the myequivalents-core can be used to access the myequivalents service in a programmatic way. As mentioned above, this type of access implies that you can access a myequivalents relational database, which you'll need to configure in your own Java projects.


###Linking via Maven
If you use Maven, as we recommend, the details are as follow.
* Use the EBI repository in your Maven's POM:
```xml
<repository>
  <id>ebi-repo</id>
  <name>EBI repo</name>
  <url>http://www.ebi.ac.uk/~maven/m2repo</url>
</repository>
```

* Declare the core dependency: 

```xml
<dependency>
  <groupId>uk.ac.ebi.fg</groupId>
  <artifactId>myequivalents-core</artifactId>
  <version>0.0.1-SNAPSHOT</version><!-- or the last version! -->
</dependency>
```

* Put a proper hibernate.properties in your project. This is usually located into src/main/resources or src/test/resources. An example copy of such file can be taken from the binary build for the myequivalents-cmdline module (the .zip that is created in target after 'mvn package'). Parameterised versions of such file are in the core module itself.

###Linking as a .jar
We do not officially support builds outside Maven, but in case that is your case, the following should work.
* Download the .jar from [here](http://www.ebi.ac.uk/~maven/m2repo/uk/ac/ebi/fg/myequivalents-core/0.0/myequivalents-core-0.0.jar) (change the version to a proper value), or build it from the myequivalents sources, going to root and issuing 'mvn package' (the final jar will be in myequivalents-core/target/).
  * Note that this jar contains only the MyEquivalents core functionality and not 3rd party dependencies, which you can list from the POM at the same URL. If you want a .jar containing all that is needed, build the command-line module and get myequivalents_deps.jar from the target/ directory.
* Define a proper hibernate.properties file for your project, as explained above, and put it in the classpath (or link it to your project the way recommended by your IDE). 

###Using the Managers
The programmatic entry point for the myequivalents system is the [uk.ac.ebi.fg.myequivalents.managers](http://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-core/src/main/java/uk/ac/ebi/fg/myequivalents/managers) package and the managers defined in this package. Here, we report code snippets taken from the JUnit tests. 

**Defining a new service**
```java
service1 = new Service ( "test.testservmgr.service1", "testservmgr.someType1", "A Test Service 1", "The Description of a Test Service 1" );
service1.setUriPrefix ( "http://somewhere.in.the.net/testservmgr/service1/" );
service1.setUriPattern ( 
  "http://somewhere.in.the.net/testservmgr/service1/someType1/${accession}" );

sc1 = new ServiceCollection ( 
  "test.testservmgr.serviceColl1", service1.getEntityType (), "Test Service Collection 1", 
  "The Description of the SC 1" 
);
service1.setServiceCollection ( sc1 );

repo1 = new Repository ( "test.testservmgr.repo1", "Test Repo 1", "The Description of Repo1" );
service1.setRepository ( repo1 );

service2 = new Service (...);

serviceMgr = new ServiceManager ();
serviceMgr.storeServices ( service1, service2 );
```

Service-related information can also be uploaded by using XML, pretty much the same way you do with the command line (see below): 

```java
String xml =
"<service-items>\n" +
"  <services>\n" +
"    <service uri-pattern='http://somewhere.in.the.net/testservmgr/service6/someType1/${accession}'\n" + 
"           uri-prefix='http://somewhere.in.the.net/testservmgr/service6/'\n" + 
"           entity-type='testservmgr.someType1' title='A Test Service 6' name='test.testservmgr.service6'>\n" +
"      <description>The Description of a Test Service 6</description>\n" + 
"    </service>\n" + 
"    <service entity-type='testservmgr.someType7' title='A Test Service 7' name='test.testservmgr.service7'" +
"           repository-name = 'test.testservmgr.repo1'" +
"           service-collection-name = 'test.testservmgr.serviceColl1'>\n" +
"      <description>The Description of a Test Service 7</description>\n" +
"    </service>\n" +
"    <service uri-prefix='http://somewhere-else.in.the.net/testservmgr/service8/'\n" +
"             entity-type='testservmgr.someType2' title='A Test Service 8' name='test.testservmgr.service8'>\n" + 
"      <description>The Description of a Test Service 8</description>\n" + 
"    </service>\n" +
"  </services>\n" +
"</service-items>";

serviceMgr.storeServicesFromXML ( new StringReader ( xml ) );
```

**Fetching services by name**
```java
ServiceSearchResult result = serviceMgr.getServices ( 
  "test.testservmgr.service6", "test.testservmgr.service7", "test.testservmgr.service8" );
for ( Service service: result.getServices () )
  // service object accessible here
```

ServiceManager can also be used to lookup service-collections ( getServiceCollections() ) and repositories( getRepositories() ) by name.

ServiceManager also contains methods to delete services ( deleteServices() ) and related objects.

**Storing mappings**
```java
EntityMappingManager emMgr = new BaseEntityMappingManager ();

// bundle b1 ( (s1, b1.1) (s2, b1.2) (s1, b1.3)
// bundle b2 ( (s2, b2.1) (s3, b2.2) )

// Stores a whole equivalence class (a bundle)
emMgr.storeMappingBundle ( 
  service1.getName () + ":b1.1", service2.getName () + ":b1.2", service1.getName () + ":b1.3" );

// Store a pair of entities that are linked together (i.e., are equivalent)
emMgr.storeMappings ( 
  service2.getName () + ":b2.1", service3.getName () + ":b2.2"
);
```

**Fetching mappings***
```java
// Fetches all the bundles each of the parameter entities belongs to
EntityMappingSearchResult result = emMgr.getMappings ( 
  false, service1.getName () + ":b1.3", service3.getName () + ":b2.2" 
);

for ( Bundle bset: result.getBundles () )
  for ( Entity entity: bset.getEntities () )
    // entity.getService() and entity.getAccession()
```

Note that there is an EntityMappingManager interface and the implementation to be used for programmatic access (BaseEntityMappingManager). While this is not the case for ServiceManager, where there is not an interface separated by its implementation,we plan to adopt the same approach in future versions and also to introduce the factory pattern. 

##The Command Line Access
The functionality in the core module is accessible via a command line too, with pretty much a 1-1 mapping between the methods in the managers and line commands.

###Building the command line binary
if you issue 'mvn package' or 'mvn install' from the root level of the source package, you'll find the command line tool in myequivalents-cmdline/target/myequivalents_shell_*.zip.

Once you explode such zip, you'll have the myeq.sh, the starting point for all the myequivalents functionality. This depends on myequivalents_deps.jar, which should be kept in the same directory, as well as on other configuration files, such as hibernate.properties. 

You should edit such .properties and make it to point at a relational database where myequivalents store entity mappings and related information. So far, we have tested myequivalents with HSQL, H2, Oracle. As mentioned earlier, the pre-defined values that are put in this file depends on the Maven profile used to build the myequivalents project and the command line tool.

###Syntax

```text
$ ./myeq.sh --help



 *** The MyEquivalents Command Line Interface ***

Command-line access to several functions in the MyEquivalents Infrastructure.

General Syntax:

 myeq.sh <command> [options]

Available Commands: 

 service store [xml-file]
   Creates/Updates service definitions and related entities (service-collections, repositories)
   Reads from the standard input if the file is omitted. See the documentation and tests for the XML format to use.

 service delete name...
   Deletes services, identified by their symbolic names
   Will generate an error if any of the service is being referred by some other entity.

 service get name...
   Gets service info, services identified by name

 service-collection delete name...
   Deletes service-collections, identified by their symbolic names
   Will generate an error if any of the service is being referred by some other entity.

 service-collection get name...
   Gets service-collection info, service-collection identified by name

 repository delete name...
   Deletes repositories, identified by their symbolic names
   Will generate an error if any of the repository is being referred by some other entity.

 repository get name...
   Gets repository info, repositories identified by name

 mapping store <service:accession|uri>...
   Creates mappings between entities, which have to be listed as pairs of identifiers

 mapping store-bundle <service:accession|uri>...
   Maps all the specified entities together, entities have to be listed as pairs of identifiers

 mapping delete <service:accession|uri>...
   Deletes mappings between entities, which have to be listed as pairs of identifiers

 mapping delete-entity <service:accession|uri>...
   Deletes entities from any mapping they are involved in, entities have to be listed as pairs of identifiers

 mapping get <service:accession|uri>...
   Fetches entity mappings

 --help
   Prints this help message

Options:
  -f,--format <out-format>    The result output format. ** ONLY 'xml' IS SUPPORTED IN THIS VERSION
  -h,--help                   Prints this help message
  -r,--raw                    Returns a raw result, i.e., with just the mappings and no details
                              about services/service-collections/repositories

16:17:54.316 [WARN ]: HHH000144: hibernate.connection.autocommit = false breaks the EJB3 specification

The End. Quitting Java with exit code 1.
Java Finished. Quitting the Shell Too.
16:17:56 [brandizi@granado myequivalents_shell_0.0.1-SNAPSHOT]$
```

**Please note**: the URIs form to specify an entity is not supported yet.

###Usage examples
**Storing a service**
```text
$ ./myeq.sh service store examples/foo_services.xml
11:05:41.782 [WARN ]: HHH000144: hibernate.connection.autocommit = false breaks the EJB3 specification

Services Updated

The End. Quitting Java with exit code 0.
Java Finished. Quitting the Shell Too.
$ 
```

The file [foo_services.xml](https://github.com/EBIBioSamples/myequivalents/blob/master/myequivalents-cmdline/src/main/assembly/resources/examples/foo_services.xml) contains the same XML-based definitions used in the examples above.

Stored service can be inspected with 'service get' (the same type of XML is returned).


**Storing a mapping**

This creates two pairs of equivalent entities:

```text
$ ./myeq.sh mapping store test.testmain.service6:fooacc1 test.testmain.service8:fooacc2 test.testmain.service8:fooacc3 test.testmain.service7:fooacc4
11:18:15.699 [WARN ]: HHH000144: hibernate.connection.autocommit = false breaks the EJB3 specification

Mapping(s) Updated

The End. Quitting Java with exit code 0.
Java Finished. Quitting the Shell Too.
$ 
```

**Storing a bundle**

This creates a whole set of entities that are equivalent each other:

```text
$ ./myeq.sh mapping store-bundle test.testmain.service6:fooacc1 test.testmain.service8:fooacc2 test.testmain.service8:fooacc3
11:13:22.624 [WARN ]: HHH000144: hibernate.connection.autocommit = false breaks the EJB3 specification

Bundle(s) Updated

The End. Quitting Java with exit code 0.
Java Finished. Quitting the Shell Too.
$ 
```

**Fetching a mapping**
```xml
$ ./myeq.sh mapping get test.testmain.service6:fooacc1 
11:25:37.149 [WARN ]: HHH000144: hibernate.connection.autocommit = false breaks the EJB3 specification
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<mappings>
    <services>
        <service xsi:type="service" entity-type="testmain.someType7" repository-name="test.testmain.repo1" service-collection-name="test.testmain.serviceColl1" name="test.testmain.service7" title="A Test Service 7" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
            <description>The Description of a Test Service 7</description>
        </service>
        <service xsi:type="service" entity-type="testmain.someType1" uri-prefix="http://somewhere.in.the.net/testmain/service6/" uri-pattern="http://somewhere.in.the.net/testmain/service6/someType1/${accession}" name="test.testmain.service6" title="A Test Service 6" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
            <description>The Description of a Test Service 6</description>
        </service>
        <service xsi:type="service" entity-type="testmain.someType2" uri-prefix="http://somewhere-else.in.the.net/testmain/service8/" repository-name="test.testmain.addedRepo1" name="test.testmain.service8" title="A Test Service 8" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
            <description>The Description of a Test Service 8</description>
        </service>
    </services>
    <repositories>
        <repository name="test.testmain.addedRepo1">
            <description>A test Added Repo 1</description>
        </repository>
        <repository name="test.testmain.repo1">
            <description>A Test Repo 1</description>
        </repository>
    </repositories>
    <service-collections>
        <service-collection name="test.testmain.serviceColl1" title="Added Test SC 1">
            <description>A test Service Collection 1</description>
        </service-collection>
    </service-collections>
    <bundles>
        <bundle>
            <entity xsi:type="entity" accession="fooacc1" service-name="test.testmain.service6" uri="http://somewhere.in.the.net/testmain/service6/someType1/fooacc1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
            <entity xsi:type="entity" accession="fooacc3" service-name="test.testmain.service8" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
            <entity xsi:type="entity" accession="fooacc2" service-name="test.testmain.service8" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
            <entity xsi:type="entity" accession="fooacc4" service-name="test.testmain.service7" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
        </bundle>
    </bundles>
</mappings>

Mapping(s) Fetched

The End. Quitting Java with exit code 0.
Java Finished. Quitting the Shell Too.
$ 
```

Using the --raw option, you will get a shorter XML, where the service-related information (i.e., the `<service>` block on top of the XML above) is omitted.


##The Web Service Interface

###Preparing the web service
A very simple way to run the server component for the web service is to run it via the Maven Jetty plug-in. Do that by: 
* go to the root source folder and issue 'mvn -P... install', as explained above (Jetty will work with the in-memory HSQL database if you don't use -P).
* cd myequivalents-web and issue 'mvn -P... jetty:run' 

If you don't notice any error message in the output of such command, you should be able to check that the service is up and running by means of any web browser. For instance, a URL that should work is [this](http://localhost:8080/ws/mapping/get?entity=test.testweb.service7:acc1), which gets some test data stored when you trigger the Jetty plug-in (the database is untouched  when you deploy the .war file, unless you pass uk.ac.ebi.fg.myequivalents.test_flag=true to the JVM). The browser should show the same XML reported in the examples above.

You can keep the Maven/Jetty instance running and use it to test the web service client (see below).

###Setting up into an application server, Tomcat
* Build the war, issuing 'mvn -P... package' from either the top level or the myequivalents-web module. See above for details about Maven profiles. 
* from myequivalents-web, run ./deploy2tomcat.sh <TOMCAT_HOME>. This assumes you're under some Unix system or using an equivalent environment (e.g., Cygnus). The script will copy the generated .war file and the hibernate.properties that corresponds to the database profile selected with -P. The script asks if you want to replace existing files.
* If you want test-data loaded into the myequivalents database, type (under Bash shell):
```bash
$ export JAVA_OPTS='-Duk.ac.ebi.fg.myequivalents.test_flag=true'
```
* Start or run the server, e.g. 'cd $TOMCAT_HOME/bin; ./catalina.sh run'
* You should be able to see some mappings via an [URL like this](http://localhost:8080/myequivalents/ws/mapping/get?entity=test.testweb.service7:acc1)

You can change the web application root '/myequivalents' by changing the name of the .war file mentioned above. [TODO: I could not find a way to detach this path from the file name in Tomcat, so they are always the same, which means it's not recommended you change the .war file name].
 
###Setting up into an application server, non Tomcat
Although we officially support Jetty and Tomcat only, the generated web application should work with any standard Java application server. What you need to do is: 
* Copy the .war into a proper destination
* Create a configuration directory named something like myequivalents-conf into an approriate location
* After having built the myequivalents-web module, as explained above, copy target/classes/hibernate.properties into the configuration directory.
* Copy context.xml into a location and name approriate for your application server. For instance, into <server_home>/conf/myequivalents.xml. The server should be able to associate this context file to the binary file myequivalents.war.
* Modify the copy of context.xml that you placed into the server, in order to set the above mentioned configuration directory via the 'myequivalents.config-location' parameter.
* If you want test data, set the Java option uk.ac.ebi.fg.myequivalents.test_flag=true (in whatever way your server's documentation tell to do so).
* Restart the server (or deploy myequivalents.war). 


##The web service client
This is the Maven module myequivalents-wscli. You can link this module into your project the same way shown above about the core package, the only difference is that 'myequivalents-core' is replaced by 'myequivalents-wscli'.

The client can be used as shown in the JUnit tests: 
```java
// /myequivalents is the application name (see previous section)
// /ws is the prefix configured by myequivalents-web/src/main/webapp/WEB-INF/web.xml 
// and in most cases there is no need to change that
EntityMappingManager mmgr = new EntityMappingWSClient ( "http://www.yourserver.net:8080/myequivalents/ws" );

EntityMappingSearchResult result = mmgr.getMappings ( false, "test.testweb.service6:acc1", "test.testweb.service6:acc2" );
// EntityMappingSearchResult is the same class shown in the other examples above
```

As you can see, the requests syntax for the web service is the same as the one used with the core API. As explained in the introduction, at the moment only the getMappings request is implemented.
