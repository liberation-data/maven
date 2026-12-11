# Drivine Maven repository

A public Maven repository for the Drivine JVM artifacts, served at
**https://maven.liberation-data.com**.

Maven Central is the canonical home for Drivine's releases. This repository is a
supplementary mirror: it carries each release as soon as it is cut, so a new
version is available here immediately while Maven Central catches up. The
artifacts are the same signed bytes that go to Central — this repository never
holds a different build under a version that also exists on Central.

No credentials are needed to read from it.

## Use it

Add it alongside Maven Central, scoped to the `org.drivine` group so it is only
consulted for Drivine artifacts.

Gradle (Kotlin DSL):

    repositories {
        mavenCentral()
        maven {
            url = uri("https://maven.liberation-data.com")
            content { includeGroup("org.drivine") }
        }
    }

Maven (`pom.xml`):

    <repositories>
      <repository>
        <id>drivine</id>
        <url>https://maven.liberation-data.com</url>
      </repository>
    </repositories>

## Publishing

Artifacts are published here automatically by each library's release workflow.
Please do not push to this repository by hand.

All Drivine libraries are licensed under Apache-2.0.
