Sevalot - Bringing inetd to Android
===================================

Primary Aim
-----------

To be extensible and configurable without re-install of app.

### inetd
inetd is a super-server that handles the socket communications and communicates with a service via the stdin, stdout and stderr thus alleviating the service of the need to perform socket communications directly. This functionality is to be provided by Servalot.

Possible applications
---------------------

Possible applications where Servalot is likely to be of value:

* HTTP server with C++ CGI
* Browser based terminal access
* HC-05 forwarding on TCP
* Presentation displays
* Chat server

### HTTP Server with C++ CGI
The HTTP server shall be extensible and support an evolving set of CGIs. Some simpler CGIs will be shell scripts other more complex ones will be C++. There is a requirement to run C/C++ implemented DSP algorithms and to display results on a webbrowser. Due to the highly extensible and active HTTP specific server side development, this needs to be implemented as a service under Servalot and not directly within Servalot. It must be possible to modify the capabilities of the HTTP service without re-installing the Servalot app. Development of the HTTP service and it's CGIs is outside the scope of this project, only a demo HTTP service shall be implemented.

#### Browser Based Terminal Access
This will be an extension to the HTTP service, most probably using WebSockets, and is outside the scope of the Servalot project. This application is mentioned only as a dependency on Servalot.

### HC-05 Forwarding on TCP
HC-05 devices are used to communicate with embedded systems.

#### HC-05 Access Server
Servalot shall listen on a TCP port allowing clients to connect and access the HC-05 module.

#### Intermediate Processing
In a potential application where a browser based GUI may require access to an embedded system via a HC-05 module, an intermediate processing service is required to convert the raw HC-05 data to HTTP data. The intermediate process will then form a hub connecting the browser client and HC-05 together. It is therefore important that the service can distinguish the data source and thus client identification must be passed from Servalot to the service. Multiplexing the data over the connection between Servalot and the service will avoid the service from having to create a dedicated socket connection to the HC-05.

### Presentation Display
Consider a smart TV with it's web browser pointing to a HTTP service hosted by Servalot. Content will be edited via a browser from another device, ie. tablet or PC. The same instance of HTTP service now has to communicate with at least two browser clients; the smart TV and the controlling device. This requires Servalot to pass information about the client so that the service may distinguish between the Smart TV and the controller. This information is in addition to the data.

### Chat server
One instance of the service must support many connected clients and be able to forward messages to all participants. In order to support chat groups, information about the clients is passed on each transaction from Servalot to the chat service.

Requirements
------------

Requirements will be refined throughout the development of the project by making use of [User Stories](http://www.agilemodeling.com/artifacts/userStory.htm). Servalot is a utility and is not a system nor is it a component of one particular system. Therefore the stakeholders are typically engineers and experimenters looking for a connectivity solution. The value provided to the stakeholder will originate from the following aspects:

* Reliability
* Ease of configuration
* Extensibility
* Features
* A service interface that is easy to use
