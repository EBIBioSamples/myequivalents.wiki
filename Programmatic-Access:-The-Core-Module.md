the myequivalents-core can be used to access the myequivalents service in a programmatic way. As mentioned above, this type of access implies that you can access a myequivalents relational database, which you'll need to configure in your own Java projects.

##Linking via Maven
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

##Linking as a .jar
We do not officially support builds outside Maven, but in case that is your case, the following should work.
* Download the .jar from [here](http://www.ebi.ac.uk/~maven/m2repo/uk/ac/ebi/fg/myequivalents-core/0.0/myequivalents-core-0.0.jar) (change the version to a proper value), or build it from the myequivalents sources, going to root and issuing 'mvn package' (the final jar will be in myequivalents-core/target/).
  * Note that this jar contains only the MyEquivalents core functionality and not 3rd party dependencies, which you can list from the POM at the same URL. If you want a .jar containing all that is needed, build the command-line module and get myequivalents_deps.jar from the target/ directory.
* Define a proper hibernate.properties file for your project, as explained above, and put it in the classpath (or link it to your project the way recommended by your IDE). 

##Using the Managers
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