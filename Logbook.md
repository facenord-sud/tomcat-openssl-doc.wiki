# Logbook

## Week 1 (16.02-22.02)
Nothing

## Week 2 (23.02-01.03)
Nothing, project is chosen

## Week 3 (02.03-08.03)
### First meeting

Numa: Setting up git repositories, start collecting the doc and downloading the code of different projects (Netty, Tomcat, Tomcat native and tc-native)

John: Contributed to git repositories, started looking at the code, contributed to the work-plan

## Week 4 (09.03-15.03)
### Second meeting

Numa: reading the doc and the code, started the presentation

John: worked on the presentation

## Week 5 (16.03-22.03)

Numa:

* building Tomcat, start playing with the examples of Tomcat and setting up TLS/SSL to Tomcat (JSSE)
* work on the presentation and the report

John: worked on both the presentation and the initial plan, read some code and documentation of OpenSSL

## Week 6 (23.03-29.03)

Numa: 

* Extracted the code from tc-native, compile it
* Started to take the code from Netty to have the same SSL support as in Netty. Not finished, but loading the native library and some other stuffs already works. See https://github.com/facenord-sud/tomcat-openssl
* Looked carefully how JSSE with Nio2 is implemented in Tomcat and writing a wiki page about that: https://github.com/facenord-sud/tomcat-openssl-doc/wiki/SSL-in-tomcat
* Started to plan how to implement OpenSSL into Tomcat

## Week 7 (30.03-05.04)

Numa:

* Define how to build and integrate the project in Tomcat
* Determine exactly how to integrate with Tomcat
* Start by implementing the classes for the integration