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

John

* installed Fedora because some issues occured while building tc native for Netty on my Debian

* installed Netty and built tc-native for Netty

* installed Tomcat and built tc-native

## Week 7 (30.03-05.04)

Numa:

* Define how to build and integrate the project in Tomcat --> ok, see the README of tomcat-openssl
* Determine exactly how to integrate with Tomcat
* Deeper look at the JSSE implementation in Tomcat
* Start to put in place the structure of the project

John

* use commands such as jstack on Netty and netty tc native (strace may get fuzzy when used on a java process) to reverse  engineer parts of the code (instead of browsing threw all the code), this may enable us to quickly find the important parts of the code

* Once I have traced the important parts of the code, I can try and figure out how to integrate it into Tomcat (perhaps also using some command like strace on Tomcat)

* Document the findings and add a wiki page about it

* Begin an implementation 

## Week 8 (6-12 April)

John leaves this project, the tasks of the last week were never done.

Numa:

* Search for a nice way how to handle the case of the SSLContext
* Implement a way to handle the case of the SSLContext
* Write a little Wiki about how the project is, what are the problems and how they will be resolved
* Search a way how to handle the SSL certificates with OpenSSL and Nio2 connector 
* Edit the Ant file to provide an easy way to compile, deploy and run the project

## Week 9 (13-19 April)

* OpenSSL seems to be initialized correctly
* SSL certificates management is simplified as much as possible. In consequence less options are available in comparaison to the JSSE implementation
* Manage to build and embed the native library
* An SSLEngine is implemented, but not working

## Week 10 (20-26 April)

* Debug the OpenSSL engine
* If debugging works, have a look at how to run tomcat test with our implementation
* Rémy Maucherat should have a look at the end of the week to the OpenSSL engine if the debugging fails

## Week 11 (27 April - 03 May)

* Did the mid-term presentation
* The openssl implementation run on my laptop
* Did some clean up
* Configured the test suite

## Week 12 (04 - 10 May)

* Make the test suite to work with my tls implementation
* enable more configuration options 

## Week 13 (11-18 May)

* The test suite work, but some tests they should not are skipped
* enable configuration options to avoid less skipped tests