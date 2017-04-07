## Introduction

Various Continuous Integration monitoring / reporting tools exist. These tools work by polling Continuous Integration servers for summary information and presenting it appropriately to users.

If a Continuous Integration server can offer a standard summary format, and a reporting tool can consume the same, then we get interoperability between reporting tools and CI Servers.

Over the years the _cctray_ format has become the de-facto standard for this purpose. Many CI servers implement their own, richer, APIs but also implement the a _cctray_ feed to support various monitoring tools, including CCMenu.

The remainder of this page describes the format. The information was resurrected from its [original home](http://web.archive.org/web/20090830044629/http://confluence.public.thoughtworks.org/display/CI/Multiple+Project+Summary+Reporting+Standard).


## Description

Summary information will be available as a plain XML string retrievable through an http GET request.

A single `<Projects>` node, the document root, which contains 0 or many `<Project>` nodes.

Each `<Project>` may have the following attributes:

name|description|type|required
----|-----------|----|--------
name|the name of the project|string|yes
activity|the current state of the project|string enum : Sleeping, Building, CheckingModifications|yes
lastBuildStatus|a brief description of the last build|string enum : Success, Failure, Exception, Unstable, Aborted, Not Build, Unknown.|yes
lastBuildLabel|a referential name for the last build|string|no
lastBuildTime|when the last build occurred|DateTime|yes
nextBuildTime|when the next build is scheduled to occur (or when the next check to see whether a build should be performed is scheduled to occur)|DateTime|no
webUrl|a URL for where more detail can be found about this project|string (URL)|yes
buildUrl|a URL to console log of a specific build|string (URL)|no
debugUrl|a URL that could an interactive debug session, most likely a ssh URI for connecting to the build. Because this is an URI/URL, it allows starting any kind of URI handler.|string (URL)|no

Clients that consume this XML should not rely on any optional attribute being present, and should degrade their functionality gracefully.

Version 2 of the schema adds:
* optional `buildUrl` and `debugUrl` which can point to the console log or an interactive ssh session for a specific build.
* New status types for build: `Unstable`, `Aborted` and `Not Build`

### Example

    <Projects>
        <Project
            name="SvnTest"
            activity="Sleeping"
            lastBuildStatus="Exception"
            lastBuildLabel="8"
            lastBuildTime="2005-09-28T10:30:34.6362160+01:00"
            nextBuildTime="2005-10-04T14:31:52.4509248+01:00"
            webUrl="http://mrtickle/ccnet/"/>

        <Project
            name="HelloWorld"
            activity="Sleeping"
            lastBuildStatus="Success"
            lastBuildLabel="13"
            lastBuildTime="2005-09-15T17:33:07.6447696+01:00"
            nextBuildTime="2005-10-04T14:31:51.7799600+01:00"
            webUrl="http://mrtickle/ccnet/"/>
    </Projects>


### Schema

    <?xml version="1.0" encoding="UTF-8" ?>
    <xs:schema version="2.0.0" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="Projects">
    <xs:complexType>
    <xs:sequence>
    <xs:element name="Project" maxOccurs="unbounded">
    <xs:complexType>
    <xs:attribute name="name" type="xs:NMTOKEN" use="required" />
    <xs:attribute name="activity" use="required">
    <xs:simpleType>
    <xs:restriction base="xs:NMTOKEN">
    <xs:enumeration value="Sleeping" />
    <xs:enumeration value="Building" />
    <xs:enumeration value="CheckingModifications" />
    </xs:restriction>
    </xs:simpleType>
    </xs:attribute>
    <xs:attribute name="lastBuildStatus" use="required">
    <xs:simpleType>
    <xs:restriction base="xs:NMTOKEN">
    <xs:enumeration value="Exception" />
    <xs:enumeration value="Success" />
    <xs:enumeration value="Unstable" />
    <xs:enumeration value="Failure" />
    <xs:enumeration value="Aborted" />
    <xs:enumeration value="Not Built" />
    <xs:enumeration value="Unknown" />
    </xs:restriction>
    </xs:simpleType>
    </xs:attribute>
    <xs:attribute name="lastBuildLabel" type="xs:NMTOKEN" use="required" />
    <xs:attribute name="lastBuildTime" type="xs:dateTime" use="required" />
    <xs:attribute name="nextBuildTime" type="xs:dateTime" use="optional" />
    <xs:attribute name="webUrl" type="xs:string" use="required" />
    <xs:attribute name="buildUrl" type="xs:string" use="optional" />
    <xs:attribute name="debugUrl" type="xs:string" use="optional" />
    </xs:complexType>
    </xs:element>
    </xs:sequence>
    </xs:complexType>
    </xs:element>
    </xs:schema>

