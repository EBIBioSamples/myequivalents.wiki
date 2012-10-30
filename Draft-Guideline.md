# Provisional guideline to myequivalents software

This guide documents the current version of myequivalents. We expect to change and extend the code, so you should expect changes in these instructions too.

## Intro
myequivalents is a system to manager cross-references between entities that can be identified by pairs of service (e.g., EBI's ArrayExpress, Wikipedia) and accession (e.g., E-MEXP-2514, Barack_Obama). See [this](http://bar.ebi.ac.uk:8080/trac/attachment/wiki/ESD/XRefs/myequivalents_pres_20120626.pdf) for an overview. For those familiar with the Semantic Web, we plan to support identification of entities via URIs and the owl:sameAs property.

## Current Status
With respect to the slides mentioned above, at the moment the software has these limitations:
* only a basic service is implemented, only mappings that are explicitly stored can be fetched back, there is no code to realise closure over service collections. Nor is the MIRAM support available yet.
* the web service implements only methods to access existing mappings. Storing new mappings or service-related information can only be done via command line or programmatically and only if one has access to the relational database that backs the myequivalents service (see below for a description of the different component types available). The idea is that, for the time being, mapping storage is something restricted to a single organization or to a few people, while accessing existing mappings is someone that can be generally available. For instance, this is a typical scenario if your organisation has to maintain a cross-reference service.  

## Architecture
(TODO:mention it is Maven-based) The myequivalents system has currently the following components.
* myequivalents-core, this contains an object model of the whole system, corresponding to what it is described in the slides above, including JPA-based mappings of classes from such model to a relational database and other code to manage the mappings (such as DAOs). The core project contains also high-level managers (the TODO package), that allows you to access myequivalents functionality, without having to worry much about the storage aspect.
* myequivalents-cmdline, this Maven module builds up a command line package, which can be installed by just unzipping a compressed archive and configured by providing database connection parameters in a configuration file. Both the programmatic access mode and the command line mode imply that you do have access to the relational database that backs myequivalents.
* myequivalents-web, this implements a REST, XML-based web service, which makes it possible to access the myequivalents functionality via the HTTP protocol and without the need to access the backing database. This module contains the server side. As noted above, for the moment only mapping fetching functionality is available in web service mode. 
* myequivalents-wscli, this is a client for the web service. If you work in Java, you have an high-level API available from this component, which is easier to use than having to build HTTP requests and parse the XML that is send back. Moreover, since both the server and the client side are based on Jersey, accessing the web service via this client is likely less error-prone.

In the following sections we give details on how to use the above components.

## Building the software
As said above, the software is based on Java and Maven. You can build it from scratch the following way.
* Clone [myequivalents github repository] (http://github.com/EBIBioSamples/myequivalents)
* cd to the root level and issue 'mvn install'

The command line package will be available as a zip into myequivalents/target, the web service client will be available as a jar in myequivalents-wscli/target, the web service will be available as a war file in myequivalents-web/target.

Regarding the command line module, you may want to specify a profile to configure the pre-configured relational database that the command line package is shipped with. Use the Maven's -P option for this and look at <profile> elements in the root-level pom, to figure out what you need in your case. Profiles named 'test_*' and having the 'test.' prefix in the configuration variables they define are used only by JUnit tests, the others are used for packaging the main files.

For instance, to build a flavour of the command line package that works with the EBI test database and runs JUnit tests in memory, the command is 'mvn -Ptest.hsql, oracle_test'. You can see in the root POM that you need such profiles in such a case.
Profiles define pre-packaged configuration options, in most cases they can be changed after installation. For instance, the command line package comes with the hibernate.properties file, which you can edit as you wish.

The web service .war is not shipped with such a file, since it's bad practice to bind .wars to components that you may want to change on your web server configuration side. You need to put hibernate.properties file in the class path seen by your web server, such as a configuration directory. We will implement database binding based on Java data sources in future.

TO BE CONTINUED
