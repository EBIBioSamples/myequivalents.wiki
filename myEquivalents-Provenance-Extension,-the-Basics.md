The provenance extension tracks change operations in myEquivalents, allowing you which users have issued them. For instance, you are able to discover which operation determined a given mapping and the myEquivalents account that was used to trigger such operation (plus, of course, details like its date/time).

In terms of Maven organisation, the modules to manage such extension are under [myequivalents-prov](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov). As you can see, they have the same structure of the main project: a [core module](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-core), plus modules for specific back-ends (eg, [database backend](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-db), [web service](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-db)).

The extension has some degree of compatibility with the main components. For instance, you may update a database with the database provenance extension and configure the provenance-based web service to use such a database, with no need for the web service client users to upgrade to the provenance version of their client. If they don't do such an upgrade, they won't be able to access to the [provenance interface](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/interfaces/ProvRegistryManager.java), but they will still see the base interfaces and database-changing operations sent through such interfaces will be recorded transparently, by the extensions installed on the server side.


## The Provenance interfaces
[ProvRegistryManager](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/interfaces/ProvRegistryManager.java) is available when a myEquivalents component is configured with [ProvManagerFactory](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/interfaces/ProvManagerFactory.java). Such interface allows you to get provenance information items, in the form of [ProvenanceRegisterEntry](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/model/ProvenanceRegisterEntry.java). As you can see, an item tracks a single myEquivalents operation, the [parameters](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/model/ProvenanceRegisterParameter.java) that it was invoked with, and the user account it was sent by.

### Examples details
This is an example, taken from a [JUnit test](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-db/src/test/java/uk/ac/ebi/fg/myequivalents/provenance/db/managers/ProvDbEntityMappingManagerTest.java), showing how to fetch provenance information about a previously occurred changes:

`
// This will transparently save provenance information, if it's configured to be
// an instance of the provenance modules, eg, ProvDbEntityMappingManager
EntityMappingManager mapMgr = mgrFact.newEntityMappingManager ( editorUser.getEmail (), testSecret );
// Save something, provenance is saved automatically
mapMgr.storeMappingBundle ( "test.testmain.service6:acc2", "test.testmain.service8:acc1" );

// A proper interface is provided with, to fetch provenance information
// ProvenanceRegisterParameter has a number of p() methods to build common parameters
ProvRegistryManager regMgr = mgrFact.newProvRegistryManager ( editorUser.getEmail (), testSecret );
List<ProvenanceRegisterEntry> proves = regMgr.find ( editorUser.getEmail (), "mapping.storeMappings", null, null, Arrays.asList ( p ( "entity", "%.service6", "acc1" ) ) );

log.info ( "------ MAPPING RECORDS:\n{}", proves );
assertEquals ( "Expected provenance records not saved (service6:acc1)!", 1, proves.size () );

proves = regMgr.find ( editorUser.getEmail (), "mapping.storeMapping%", null, null, Arrays.asList ( p ( "entity", "%.service8", "acc1" ) ) );
log.info ( "------ MAPPING RECORDS:\n{}", proves );
assertEquals ( "Expected provenance records not saved (service6:acc1)!", 2, proves.size () );
`

The find() method from the [ProvRegistryManager](https://github.com/EBIBioSamples/myequivalents/blob/provenance/myequivalents-prov/myequivalents-prov-core/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/interfaces/ProvRegistryManager.java) allows you to search a provenance record by user, operation, or the parameters passed to an operation. The non-null values passed to such method are AND-combined. Two more Date parameters can be passed to find(), which allows for searching over a period during which an operation occurred.

The operations are identified by strings, most of such strings follow the general pattern: "component.method", where component is one of the [myEquivalents managers](https://github.com/EBIBioSamples/myequivalents/wiki/Programmatic-Access). Similarly, operations are strings that correspond to the class names in the [myEquivalents model](https://github.com/EBIBioSamples/myequivalents/tree/master/myequivalents-core/src/main/java/uk/ac/ebi/fg/myequivalents/model).

You can know which strings are used for both operations and model elements, by looking at the comments in the [database implementations for the managers](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-db/src/main/java/uk/ac/ebi/fg/myequivalents/provenance/db/managers).