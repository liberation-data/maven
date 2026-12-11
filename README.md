# Drivine Maven repository

A supplementary fallback mirror for Drivine's JVM artifacts, served at
**https://maven.liberation-data.com**.

## Get Drivine from Maven Central

Drivine's releases are published to **Maven Central**, under the `org.drivine`
group — that is the canonical source, and the one to depend on. See
[drivine.org](https://drivine.org) for each library's coordinates and install
steps. You do not need to add this repository.

## What this repository is

This is a supplementary mirror that Drivine's own continuous integration relies
on. It carries each release's JVM artifacts — the same signed bytes that go to
Maven Central — as soon as a release is cut, so Drivine's builds keep resolving
while Central finishes indexing a new version or is rate-limiting.

It only ever serves the `org.drivine` group, and it never holds a different
build under a version that also exists on Central. No credentials are needed to
read from it.

## Publishing

Artifacts are published here automatically by each library's release workflow.
Please do not push to this repository by hand.

All Drivine libraries are licensed under Apache-2.0.
