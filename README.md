# Drivine Maven repository

A public Maven repository for the Drivine JVM artifacts, served at
**https://maven.liberation-data.com**.

This is a supplementary development and pre-release channel. General-availability
releases are published to Maven Central; this repository carries releases as they
are cut, available immediately and with no credentials required to read.

## Use it

Gradle (Kotlin DSL):

    repositories {
        mavenCentral()
        maven { url = uri("https://maven.liberation-data.com") }
    }

Maven (`pom.xml`):

    <repositories>
      <repository>
        <id>drivine</id>
        <url>https://maven.liberation-data.com</url>
      </repository>
    </repositories>

All Drivine libraries are licensed under Apache-2.0.
