# Maven CRX Plugin 1.0.4

+ [Introduction](#intr)
+ [Installation](#inst)
+ [Usage](#usg)
+ [Configuration](#conf)

## <a name="intr"></a>Introduction

This document describes a [Maven](http://maven.apache.org) plugin used for uploading, installing and replicating artifacts to a running [CRX](http://www.day.com/day/en/products/crx.html) 2.1 or better based application (like Adobe CQ5) using official [CRX API](http://dev.day.com/content/docs/en/crx/current/how_to/package_manager.html#Package%20Manager%20HTTP%20Service%20API). Thanks to that feature, development process can be automated up to the deployment step of final application which makes developer's work more easy. The plugin is able to detect subtle errors (such as xml parsing exception) during package installation. It was tested with CQ 5.4 (CRX 2.2) and CQ 5.5 (CRX 2.3).

Maven CRX Plugin provides the following goals:
<table>
  <tr><th>Goal</th><th>Description</th></tr>
  <tr><td>crx:upload</td><td>Uploads a selected artifact to a running CRX instance</td></tr>
  <tr><td>crx:install</td><td>Installs previously uploaded artifact in a running CRX instance (invokes crx:upload goal before running itself)</td></tr>
  <tr><td>crx:activate</td><td>Activates (replicates and installs) previously uploaded artifact on all publish instances (requires CRX 2.3 / CQ 5.5)</td></tr>
  <tr><td>crx:statusCheck</td><td>Checks status of CRX Package Manager service</td></tr>
</table>

## <a name="inst"></a>Installation

Plugin requires Maven 3.0.3 (or newer) to work (previous versions may work also, but they have not been tested).

### Using Maven repository

Since version 1.0.2 Maven CRX Plugin is available in official remote Maven repository (<http://search.maven.org/#search|ga|1|maven-crx-plugin>). To start using it simply add proper configuration tag in your pom.xml. See usage section.

### Manual installation

Also, you can always build it by yourself and deploy it to your local Maven repository. To do so simply:

Checkout the source code:

    cd [folder of your choice]
    git clone git://github.com/Cognifide/Maven-CRX-Plugin.git
    cd Maven-CRX-Plugin

Compile and install (or deploy):

    mvn clean package install

Provided that build succeeded, plugin is now available for your Maven projects.

## <a name="usg"></a>Usage

To use the plugin, add the following definition to your parent pom.xml and/or in every submodule accordingly:

    <build>
      <plugins>
        <!-- Configure Maven CRX Plugin in current POM -->
        <plugin>
          <groupId>com.cognifide.maven.plugins</groupId>
          <artifactId>maven-crx-plugin</artifactId>
          <version>1.0.4</version>
          <configuration>
            <skip>true</skip>      <!-- We may want to disable this plugin in parent POM -->
          </configuration>
        </plugin>
        (...)
      </plugins>
      <pluginManagement>
        <plugins>
          <!-- Configure Maven CRX Plugin in parent POM to take effect in submodules -->
          <plugin>
            <groupId>com.cognifide.maven.plugins</groupId>
            <artifactId>maven-crx-plugin</artifactId>
            <version>1.0.3</version>
            <configuration>        <!-- See 'Configuration' section below for more options -->
              <url>http://crx-machine:5402</url>
              <user>${crx.username}</user>
              <password>${crx.password}</password>
            </configuration>
          </plugin>
          (...)
        </plugins>
      </pluginManagement>
    </build>

_It is recommended that you extract the URL, user and password values into a separate properties and store them in the `~/.m2/settings.xml` file - so that each developer can have independent configuration(s)._

## <a name="conf"></a>Configuration

Maven CRX Plugin can be configured using `<configuration>` element (see _Usage_ sample above) with following tags:

<table>
  <tr><th>Property</th><th>Default Value</th><th>Description</th></tr>
  <tr><td><code>url</code></td><td><code>http://localhost:5402</code></td><td>The URL of the running CRX instance.</td></tr>
  <tr><td><code>user</code></td><td><code>admin</code></td><td>The user name to authenticate at the running CRX instance.</td></tr>
  <tr><td><code>password</code></td><td><code>admin</code></td><td>The password to authenticate at the running CRX instance.</td></tr>
  <tr><td><code>packageFileName</code></td><td><code>${project.build.directory}/${project.build.finalName}.zip</code></td><td>Artifact file name to be uploaded and installed.</td></tr>
  <tr><td><code>force</code></td><td><code>true</code></td><td>Forces plugin to upload the artifact even there is already one with the same name in CRX repository.</td></tr>
  <tr><td><code>packageManagerSuffix</code></td><td><code>/crx/packmgr/service</code></td><td>An optional URL suffix which will be appended to the <code>url</code> for use as the real target URL of package manager. Current default value supports recent version of CRX API so there is no need to change it at the moment.</td></tr>
  <tr><td><code>skip</code></td><td><code>false</code></td><td>Indicates whether to skip this step even though it has been configured in the project to be executed.</td></tr>
  <tr><td><code>retryCount</code></td><td><code>1</code></td><td>Defines how many times CRX Package Manager service status will be checked.</td></tr>
  <tr><td><code>waitingTime</code></td><td><code>2000</code></td><td>Defines interval between each CRX Package Manager service call.</td></tr>
</table>

_Please note that it is always possible to override those parameters from command line by referencing a system property that user can provide using `-D` option. Every such a parameter should be proceed by a `crx.` prefix,
i.e.: `mvn ... crx:install -Dcrx.password=secure`_

If your Maven instance reports that `No plugin found for prefix 'crx'` you may need to add following elements to `~/.m2/settings.xml` file:

    <settings>
    (...)
      <pluginGroups>
        <pluginGroup>com.cognifide.maven.plugins</pluginGroup>
      </pluginGroups>
    </settings>

## Goal: crx:upload

The **upload** goal simply uploads specified file to the running instance of CRX repository. In most cases it would be any artifact build by Maven in proceeding goal: a jar file or zip package. Proper file can be selected using `<package.file>` configuration element, i.e.: `<packageFileName>${project.build.directory}/${project.build.finalName}.zip</packageFileName>`.

### Use

You can invoke **upload** goal by running following command:

    mvn clean package assembly:single crx:upload

## Goal: crx:install

The **install** goal sends request to running instance of CRX repository to install previously uploaded package. To be properly installed, this should be a valid CRX package.
Please note that before running this goal, **upload** goal is always being invoked before to ensure that there is a proper package upoaded already.

### Use

You can invoke **install** goal by running following command:

    mvn clean package assembly:single crx:install

## Goal: crx:activate

The **activate** goal sends request to running instance of CRX repository to replicate and install previously uploaded package on publish instances. Please note that before running this goal, **upload** and **install** goals are always invoked to ensure that there is already a proper package installed. The **activate** goal is only supported by CRX 2.3 (CQ 5.5).

### Use

You can invoke **activate** goal by running following command:

    mvn clean package assembly:single crx:activate

## Goal: crx:statusCheck

The **statusCheck** goal sends request to running instance of CRX repository to check if CRX Package Manager service is running. This will allow to prevent situation when CRX package upload process failed because CRX Package Manager service is not available.

### Use

You can invoke **statusCheck** goal by running following command:

    mvn clean package assembly:single crx:statusCheck