**This document is currently a work-in-progress and thus very incomplete
and not tested in any way.**

## Background: Skeletons version Library

Currently the Arrowhead consortium provides client library skeletons.
These are stand-alone examples of how to implement an Arrowhead
application system that communicates with the Arrowhead Core systems.
The skeletons are intended to be downloaded by application system
developers, and then modified into a system that fits the their project.
The positive in this approach is that it allows for maximum flexibility
as the application system developers can easily change anything in the
skeletons, and thereby adopt them to their needs.

However, this also come at a cost. Each time a new application system is
made these skeletons are essentially copied, leaving numerous cases of
code duplication in its wake. Now, any good practices in software
development will state that code duplication is bad - or at the very
least a bad smell that have to be investigated. One of the primary
reasons being bugs. If a serious security flaw were to be found in these
skeletons, hundreds of application systems will have to be manually
updated - mostly likely Arrowhead in a state where many application
systems has not been updated thus have security issues.

The client library is an alternative to the skeletons, proposed to
reduce code duplication, make it easier to implement application
systems, and allow the consortium to fix flaws in the client code
without any actions required by application system developers (well, in
some cases). Where skeletons are essentially code that are downloaded
and modified, libraries are _not_ modified and are therefore typically
distributed in a binary format in addition to the code. Where the
library reduces code duplication, it also introduces rigidity. Where
code can easily be modified in a skeleton, a library would have typical
have to explicit support modifications, for example by allowing
application system developers to inherit (and thereby override methods)
or supply listeners to modify the behaviour.

The client library described below have been designed to simplify the
develop of application systems, yet make it clear for the developers
when they are communicating with an Arrowhead Core system, and which
one. It will therefore contain a number of classes with names ending in
with Client, like the OrchestrationClient. These emphasises the
communication with core system and let the developer apply the theory
from the generic Arrowhead courses, telling that a consumer should look
up the provider using the Orchestration core system. The library has
also been designed to support a wide range of different use cases,
letting the application system developers tailor its behaviour to their
needs. However, it has only been tested on a very few use cases so far,
and thus please do not hesitate to report missing features or
inconveniences through
[GitHub issues](https://github.com/arrowhead-f/client-java/issues).

## The Client Library

The Client library is developed under the official Arrowhead Client
repository in the refactored branches, currently
[feature/refactored+common](https://github.com/arrowhead-f/client-java/tree/feature/refactored+common)
is the most recent head, which (in contrast to
[feature/refactored](https://github.com/arrowhead-f/client-java/tree/feature/refactored))
supports installation of application systems with Debian packages. The
branch matches with the Core repository branch
[feature/common](https://github.com/arrowhead-f/core-java/tree/feature/common),
where the two in common will allow core and client systems to be
installed side-by-side on the same Debian-based server.

### Installation

(This guide is written for Linux, for other operating systems you may
have to adapt some of the commands yourself.)

The following procedure describes how application system developers
should currently download and install the library. For a guide on how to
do development on the client library (in combination with the core
system), see:
[Setting up an Intellij IDEA project for Arrowhead development](https://github.com/arrowhead-f/core-java/wiki/Setting-up-an-Intellij-IDEA-project-for-Arrowhead-development).
Note that building application systems with Maven (even through IntelliJ
IDEA) requires the `mvn install` step below.

Currently, no binary packages are provided. Ideally, the Client library
should be provided within a Maven repository for developers to easily
include this in their projects - preferably the official one, but
alternatively in a 3rd party repository by the consortium. However, for
now, the only way is to download the code and compile it for yourself:

```bash
git clone https://github.com/arrowhead-f/client-java.git
cd client-java
mvn compile
```

To include the Client library in other Maven projects, install it into
your local Maven repository:

```bash
mvn install
```

When generating Debian install packages for your application systems,
you will also need the packages for the client library. These can be
generated with:

```bash
mvn package
```

Note, that this will generate both the `arrowhead-common` and the
`arrowhead-client-common` packages. The `arrowhead-common` package is
the same as generated for the core systems (assuming you used the
[feature/common](https://github.com/arrowhead-f/core-java/tree/feature/common)
branch), and thus is only required for systems not already having the
core systems installed. Clients, build with this client library, should
work against all (recent) branches of the core systems, you will only
need the
[feature/common](https://github.com/arrowhead-f/core-java/tree/feature/common)
branch to install core and client systems side-by-side.

### Your First Application Systems

We now illustrate the use of the Client Library, using the four basic
examples from the skeletons but using the library instead. Note that the
code is available in the Client repository along the library code. Let
us call this project for "Demo".

#### The Demo Common

Most project will need a module for sharing common classes and
functionality. For this Demo project we will create a `demo-common`
package to hold the data model used in the communication. The `pom.xml`
file is pretty straight forward:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>client</artifactId>
        <groupId>eu.arrowhead</groupId>
        <version>4.1.1-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>demo-common</artifactId>
    
    <dependencies>
        <dependency>
            <groupId>eu.arrowhead</groupId>
            <artifactId>arrowhead-client-common</artifactId>
        </dependency>
    </dependencies>

</project>
```

The dependency on `arrowhead-client-common` is optional, in our case
this is only required because of our model classes uses a feature from
one of its dependencies (we could have added that one instead).

![Test](http://www.plantuml.com/plantuml/svg/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000)

#### The Demo Provider


## Multi-lingual Library Specification 