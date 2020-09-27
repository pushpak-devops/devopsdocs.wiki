**What is basic difference of the Tomcat and Apache**

**Apache** also well known to be Apache HTTP Server

The sole or core purpose of the Apache Server is to serve the static contents like video, audio, text files, HTML to the web-based clients. This is more comes into the picture where logic is based on the client's user like whether its logged-in , first time etc or what client has done the interactions in the last session.

I can say one can use when no back-end interactions are required and requests can be handled at the web end.

The Apache HTTP server doesn't require any pre-requisite and can be installed in any new machine Linux or Windows etc

Also, If a request is for a simple, static file such as HTML or an image, the Apache web server will send that file back to the client. If the request requires some logic, the Apache web server passes the request to the Tomcat server

**Tomcat** on the other hand we've this server

The sole purpose of the Tomcat servers to serve the logics that may needs data to be fetched on some implemented logics from DB. If a request requires to perform logic, a Tomcat server may need to interact with a relational database, a NoSQL datastore or even a message queue. These resources are said to be part of the back-end tier -- or the third tier -- in a modern architecture.

This has some pre-requisites prior installing the server. This requires a JDK installation, along with a properly configured JAVA_HOME environment variable. The dynamic nature of Apache Tomcat comes from logic implemented in Java code form that is written and deployed to it.

**Nowadays, 3 tier application architecture is being implemented where the static pages like HTML, videos , audios are being served at layer 2 where we've the Apache HTTP server and for any request that needs a logic or an interaction with DB, batches to be run is being performed by Tomcat**

