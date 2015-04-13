[myequivalents](https://github.com/EBIBioSamples/myequivalents) is a system to manage cross-references between entities that can be identified by pairs composed of a service name (e.g., EBI's ArrayExpress, Wikipedia) and an accession (e.g., E-MEXP-2514, Barack_Obama). For those familiar with the Semantic Web, we plan to support identification of entities via URIs and the owl:sameAs property. For those who already know MIRIAM and identifiers.org, myequivalents is more general than them and we plan to support these services in future.

**Please, see [this presentation](http://www.slideshare.net/mbrandizi/myequivalents-pres-20130214) before reading this guide.**

##Current Status
With respect to the slides mentioned above, at the moment the software has these limitations:
* only a basic service is implemented, only mappings that are explicitly stored can be fetched back, there is no code that implements closure over service collections.
* MIRIAM support is not available yet.

## Where to go from here
* [Architecture](wiki/Architecture)
* [myEquivalents Configuration](wiki/myEquivalents-Configuration)
* [Building the Software](wiki/Building-the-MyEquivalents-Software)
* [The Programmatic Access](wiki/Programmatic-Access)
* [The Command Line Access](wiki/The-Command-Line-Access)
* [The Web Service](wiki/The-Web-Service)
* [The Web Service Client](wiki/The-Web-Service-Client)
* [REST Description for the Web Service](wiki/REST-Description-for-the-Web-Service)
* [The Backup Interface](wiki/Backup)

## The Provenance Extension
* [The Basics of the myEquivalents Provenance extension](wiki/myEquivalents-Provenance-Extension,-the-Basics)
* [The Programmatic/Database extension](Programmatic-Access-to-the-Provenance-Extension)
* [The Command Line Support to Provenance](Command-Line-Support-to-Provenance)
* [The Extensions for the Web Service](The-Provenance-Extensions-for-the-Web-Service-(Server-and-Client))
