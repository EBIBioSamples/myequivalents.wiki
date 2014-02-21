As [explained elsewhere](wiki/Architecture), the myEquivalents software is based on Java and Maven. You can build it from scratch as described in this page. Note that we assume familiarity with Unix command line interface. Maven and Java knowledge are useful too.

* Clone the [myequivalents github repository] (http://github.com/EBIBioSamples/myequivalents)
* cd to the root level and issue 'mvn install'. Add the -P<profile-name> option to set up a suitable back-end profile (see below).

After this, the command line package should be available as a .zip file into myequivalents/target, the programmatic interface, the relational database back end and the web service client should be available as a .jar files in myequivalents-core/target, myequivalents-core/target and myequivalents-wscli/target respectively, the web service will be available as a .war file in myequivalents-web/target. You need to include one or more such files in your Java classpath, depending on how you want to [configure](wiki/myEquivalents-Configuration) your myEquivalents installation.

##Database Profiles
By default, myEquivalents is shipped with a relational database as backing storage system. Such database can be configured by either changing files in the installed packages, or by pre-configuring such files during the package build. The latter is based on Maven profiles. There are two types of profiles defined (and definable) in the root POM that affect the building process.

Profiles named test.* are database configurations used for JUnit tests (or other types of tests). Usually these configurations are not included on the main build of a module, which generates the binary distribution file (e.g., a .jar or a .war). 

Profiles named differently than that may affect a main build. For example, if you issue: 
`mvn -Ptest.hsql,oracle_test test` all the JUnit tests will be run against a volatile in-memory database, while modules like the command line will be shipped with a [default configuration file](http://github.com/EBIBioSamples/myequivalents/blob/master/myequivalents-cmdline/src/main/assembly/resources/myeq-manager-config.xml) that points at the EBI test database.

As you can see in such XML, profiles affect Spring Bean configuration files, since myEquivalents [configuration](wiki/myEquivalents-Configuration) are based on such a file.

##Setting up the database back end
TODO: a command for the command line interface to create an admin user.

