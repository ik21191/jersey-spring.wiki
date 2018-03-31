_**What is REST**_ : _**REST**_ is an architectural style which is based on web-standards and the _**HTTP**_ protocol. 

In a REST based architecture everything is a resource. A resource is accessed via a common interface based on the HTTP standard methods. In a REST based architecture you have a REST server which provides access to the resources. A REST client can access and modify the REST resources.

Every resource should support the HTTP common operations. Resources are identified by global IDs (which are typically URIs).

REST allows that resources have different representations, e.g., text, XML, JSON etc. The REST client can ask for a specific representation via the HTTP protocol (content negotiation).

**@PathParam**

**@FormParam**

**@QueryParam**

**@HeaderParam**