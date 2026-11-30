---
slug: "manual/bluetape4k-aws/1.1/modules/bluetape4k-aws-bom"
manualId: "bluetape4k-aws-bom"
id: "bluetape4k-aws-bom"
title: "AWS Bill of Materials"
locale: "en"
kind: "library"
gradlePath: ":bluetape4k-aws-bom"
sourceDir: "bom"
releaseRef: "1.1.0"
artifact: io.github.bluetape4k.aws:bluetape4k-aws-bom
manual:
  id: "bluetape4k-aws-bom"
  repository: "bluetape4k-aws"
  group: "foundation"
  kind: "library"
  sourceCommit: "6c1ac6b59551c45fe4ad91cbd32b272ee7ceef3a"
  sourcePath: "docs/manual/bluetape4k-aws/en/modules/bluetape4k-aws-bom.md"
  minorVersion: "1.1"
  releaseRef: "1.1.0"
  releaseCommit: "bd271678c5a4dc16655280479c593894cfbb0cfa"
  sourceDir: "bom"
  layer: "build"
---


> Library manual grounded in the 1.1.0 release source.

## Problem

A narrow BOM that aligns the published bluetape4k AWS libraries. Application code should normally import the central `bluetape4k-dependencies` platform instead.

## When to use it

Use it only when a build intentionally consumes AWS repository artifacts without the rest of the bluetape4k release train.

## Coordinates

Applications select one central BOM version.

```kotlin
dependencies {
    implementation(platform("io.github.bluetape4k:bluetape4k-dependencies:<version>"))
    implementation("io.github.bluetape4k.aws:bluetape4k-aws-bom")
}
```

AWS service SDKs follow a `compileOnly` policy; add the services actually used as runtime dependencies.

## Core concepts

The BOM carries dependency constraints; it contains no runtime code. `bluetape4k-dependencies` composes this BOM with the other repository BOMs.

## Quick start

```kotlin
dependencies {
    implementation(platform("io.github.bluetape4k:bluetape4k-dependencies:<version>"))
    implementation("io.github.bluetape4k.aws:bluetape4k-aws-java")
    implementation("software.amazon.awssdk:s3")
}
```

`<version>` is the only bluetape4k version an application selects.

## API by task

Import the platform and omit versions from `bluetape4k-aws-java`, `-kotlin`, `-exposed`, `-spring-boot`, and `-ktor`.

## Recommended patterns

Put client and background-job ownership at one application boundary. Configure region, credentials, and endpoints once instead of rebuilding them per call.

## Integrations

The BOM aligns bluetape4k libraries, but service SDK modules remain explicit runtime choices because the library declares them `compileOnly`.

## Configuration

Declare the central platform once in a convention plugin or shared dependency block.

## Failure modes

A missing service SDK causes class-loading or bean back-off symptoms. A separately pinned repository BOM can create incompatible cross-repository versions.

## Operations

Upgrade the central BOM as one reviewed change and run compile plus integration tests for the services actually enabled.

## Testing

Run `./gradlew :bluetape4k-aws-bom:dependencies` in this repository and dependency insight in the consuming application.

## Workshops and learning path

Start with the central platform, choose one library, add one service SDK, and then follow the matching S3, DynamoDB, SQS, or Exposed example.

## Limitations

This BOM does not add AWS SDK service jars, create clients, or configure credentials.

<!-- release-readme-diagrams:start -->
## Release diagrams

These diagrams are loaded directly from README assets published with the `1.1.0` release and pinned to its immutable commit. They describe this manual's released structure and runtime flows, not later Snapshot changes. Select a preview to open the SVG at the same release commit.

### bom Architecture diagram

[![bom Architecture diagram](https://raw.githubusercontent.com/bluetape4k/bluetape4k-aws/bd271678c5a4dc16655280479c593894cfbb0cfa/docs/images/readme-diagrams/bom-architecture-01.png)](https://github.com/bluetape4k/bluetape4k-aws/blob/bd271678c5a4dc16655280479c593894cfbb0cfa/docs/images/readme-diagrams/bom-architecture-01.svg)

_Release README: [`bom/README.md`](https://github.com/bluetape4k/bluetape4k-aws/blob/bd271678c5a4dc16655280479c593894cfbb0cfa/bom/README.md)_

<!-- release-readme-diagrams:end -->

## Sources

- [Release source: `bom/build.gradle.kts`](https://github.com/bluetape4k/bluetape4k-aws/blob/1.1.0/bom/build.gradle.kts)
