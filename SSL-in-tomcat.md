# SSL in Tomcat

To enable TLS/SSL encryption with Tomcat, you need to edit the configuration file and configure the Connector. Two possible configurations: 

* With JSSE
* With APR

An interssting point is that you need to specify the protocol (the Java class used) which is `org.apache.coyote.http11.Http11Nio2Protocol` or `org.apache.coyote.http11.Http11AprProtocol`

More infos: https://tomcat.apache.org/tomcat-8.0-doc/ssl-howto.html

With JSSE, the basics tasks of sll are done in the package `apache.tomcat.util.net.jsse`
The intialization of SSL is done in the class `org.apache.coyote.http11.Http11Nio2Protocol`
Handshaking, decoding and encoding are done in the class `org.apache.tomcat.util.net.SecureNio2Channel`

![basic uml diagram of ssl in tomcat](https://github.com/facenord-sud/tomcat-openssl-doc/blob/master/ssl-uml.png#)

## org.apache.coyote.http11.Http11Nio2Protocol

Do some settings and other stuffs and d'ont really undeerstand from now. It seemes that that the inner class Http11ConnectionHandler deal with socket. Like processing a new request and releasing the resource when neede.

* extends `AbstractHTTP11JsseProtocol`
* set endpoint to `org.apache.tomcat.util.net.Nio2EndPoint` The endpoint is the class responsible of dealing with the connections of the clients. Ie, intializing the protocol (and initializing SSL if needed), creating socket, managing multi-threading, etc

## org.apache.tomcat.util.net.Nio2EndPoint
Deal with the requests of the client for a given context.

Contains a `handler` which is responsible of reading/writing to/from a socket and encrypting/decrypting datas if needed

* extends from `AbstractEndPoint<Nio2EndPoint>
* SSL initialization is done here

What I have understand it, the strucuture is like this:

1. Intialize the endpoint with the `bind()` method
2. Start it with `startInternal()`
3. Process a connection
    1. setup how to process it with `setSocketOptions()` --> typically say to the socket to ssl encryption and how
    2. process the socket --> done with the inner class `SocketProcessor` which will do some checking (testing for handshaking for example) and pass it to the `handler` which will effectively read and write
    3. Close the socket
4. Stop the endpoint with `stopInternal()`
5. Release resources with `unbind()`

**Note:** This endpoint treat the new socket in a multi-threaded way. I do not treat that here.

### bind()
 * Do some stuff
 * if is ssl enabled
    * initialize a new ssl implementation of type `org.apapche.util.net.SSLImplementation` with factory pattern. For now, the only choices the `org.apache.util.net.jsse.JSSEImplementation`
    * intialize an SSL context of type `javax.net.ssl.SSLContext` with the help of `org.apache.tomcat.util.net.SSLUtil` obtained from the `SSLIMplementation`
    * initialize an server session conext
    * configure server session context depending of parameters (in particular from the configuration of the connector)
    * get enabled ciphers and protocols
    
### startInternal()

The only imprtant things is that it initialize a new `SSLImplementation`

### unbind()

set `sslContext to null`

### setSocketOptions()

* if `sslContext` is not null
 * initialize an ssl engine of type `javax.net.ssl.SSLEngine` with the method `createSSLEngine()`
 * if the channel is null, get the `appBufferSize` with `engine.getSession().getApplicationBufferSize()`
 * the channel is of type `apache.tomcat.util.net.SecureNio2Channel`, initialize if not being cached
 * pass the ssl engine to the channel
 
## SecureNio2Channel

is responsible of treating the connections. it means:
* handshaking
* reading (decoding datas)
* writing (encoding datas)
* other tasks like flushing and closig^ng the socket

## APR

Apr implements SSL with the OpenSSL library and native socket and the code ahs not been carefully studied. The native library is loaded during the `bind()` method
Nio has not been studied for now.

## Our project

* The binding to openssl can be easily extracted from tc-netty. It is already done.
* For loading the native library, netty gives classes for that. The required code has been extracted.
* All the logic of using openssl is already implemented in netty in the package `io.netty.handler.ssl` from the module Netty/Common. We should take from there the most part of the code, to have something like the package `apache.tomcat.util.net.jsse`
* The big work will be to integrate what already exists in the tomcat architecture. Probably by creating three classes:
    * Http11OpenSSlProtocol --> see if really usefull or if we can use Http11Nio2Protocol
    * OpenSSLEndpoint extend Nio2EndPoint
    * a channel: OpenSSLChannel
* Again all the logic already exists in netty (see the mentioned package and the corresspondig test suite): Basically, we will need to replace the Netty BytBuff by the Nio2 socket. Really approximatively.

## Todos

* Check if what is explained here is correct.
* find a nice way of building our project and integrate it to tomcat. I see two possibilities:
    1. build a separate project and require the necessary tomcat code. Probably with maven by adding the tomcat dependencies needed, compiling, building the JAR without the tomcat dependencies included and include the JAR in Tomcat
    2. fork Tomcat and adding classes directly in Tomcat. Needs to add ant tasks for building the native lib and maybe to change a little bit the code of how to load the native lib
* Carrefully determine what to implement, what can be used and how
* Start coding

 