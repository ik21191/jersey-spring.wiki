_**What is REST**_ : _**REST**_ is an architectural style which is based on web-standards and the _**HTTP**_ protocol. 

Web Standards: Web standards are rules and guidelines established by the World Wide Web Consortium (W3C) developed to promote consistency in the design code which makes up a web page. Without getting technical, simply it's the guideline for the mark-up language which determines how a web page. displays in a visitor's browser window.

In a REST based architecture everything is a resource. A resource is accessed via a common interface based on the HTTP standard methods. In a REST based architecture you have a REST server which provides access to the resources. A REST client can access and modify the REST resources.

Every resource should support the HTTP common operations. Resources are identified by global IDs (which are typically URIs).

REST allows that resources have different representations, e.g., text, XML, JSON etc. The REST client can ask for a specific representation via the HTTP protocol (content negotiation).

**@PathParam**

**@FormParam**

**@QueryParam**

**@HeaderParam**

**Returning whatever**: When returning an instance of a class which is annotated with **XmlRootElement**, Jersey takes care of determining the return type, and converting the object into the required representation. No fuss, no muss needed.

_**How to use the @Context annotation**_ : This annotation can be used to get servlet-api specific object like HttpServletRequest, HttpServletResponse, ServletConfig, ServletContext to the currently executing Rest End Point 

_**Reference**_ : https://readlearncode.com/java-ee/what-is-javax-ws-rs-core-context-httpheaders-and-uriinfo/

Questions: https://www.wisdomjobs.com/e-university/restful-java-web-services-interview-questions.html

_**What is JAX-RS and Jersey**_ : JAX-RS is an specification (just a definition) and Jersey is a JAX-RS implementation.

_**The real example**_: Imagine that there is a benevolent organization that creates (and gives away for free) designs for cars. Manufacturers around the world recognize that those designs are good and implement real cars based on those designs. Well, JAX-RS is just like a plan or design on how to build RESTful APIs, and software manufacturers recognize it and implement those ideas with real RESTful APIs, one of this is called Jersey, but there are others (i.e. RESTEasy). Just as many other manufacturers besides Toyota may use the designs to create their own version of cars.

https://www.quora.com/in/In-simple-terms-what-is-JAX-RS-and-Jersey-in-the-context-of-restful-web-services-using-Java

_**Exception Handling**_: https://www.java4s.com/web-services/exception-handling-in-restful-web-services-jax-rs-with-jersey/

**ResourceConfig** : https://stackoverflow.com/questions/45625925/what-exactly-is-the-resourceconfig-class-in-jersey-2

https://blog.dejavu.sk/2013/11/19/registering-resources-and-providers-in-jersey-2/