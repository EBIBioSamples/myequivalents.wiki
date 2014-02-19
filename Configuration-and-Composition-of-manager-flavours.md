##Composition of myEquivalents Managers

As explained elsewhere, managers [TODO: link] are the way to access myEquivalents functionality. These consists of a set of interfaces and several implementations, such as the database implementation or the web service implementation.

Implementation flavours can be flexibly chained and combined, to suit a variety of functional and access needs. This is an example: 

![managers composition in myEquivalents](TODO:IMG/component_composition.png)

Here, there is a command line interface accesses a relational back-end directly (which is how the command line is configured by default), while another user is using another command line instance, which in turn uses the web service client (and the web service server) to gain access to the relational back-end. The same web service server is used by an app, by means of the web service client.

###How to configure it via Spring bean configuration file
