The provenance extension tracks change operations in myEquivalents, allowing you which users have issued them. For instance, you are able to discover which operation determined a given mapping and the myEquivalents account that was used to trigger such operation (plus, of course, details like its date/time).

In terms of Maven organisation, the modules to manage such extension are under [myequivalents-prov](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov). As you can see, they have the same structure of the main project: a [core module](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-core), plus modules for specific back-ends (eg, [database backend](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-db), [web service](https://github.com/EBIBioSamples/myequivalents/tree/provenance/myequivalents-prov/myequivalents-prov-db)).



The cre 