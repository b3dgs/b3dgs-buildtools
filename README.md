# B3DGS Build Tools
[![Build](https://github.com/b3dgs/b3dgs-buildtools/actions/workflows/ci-cd.yml/badge.svg?branch=master)](https://github.com/b3dgs/b3dgs-buildtools/actions/workflows/ci-cd.yml) [![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=b3dgs_b3dgs-buildtools&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=b3dgs_b3dgs-buildtools) [![Maven Central](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-buildtools/badge.svg)](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-buildtools) [![Dev](https://img.shields.io/badge/dev-v3.0.0%20SNAPSHOT-yellow.svg)](https://github.com/b3dgs/b3dgs-buildtools/milestone/1) [![License](https://img.shields.io/github/license/b3dgs/b3dgs-buildtools)](/LICENSE)

Build configuration files shared by the B3DGS Java projects, packaged as a JAR of resources.

## Content

| File | Use |
|---|---|
| `checkstyle-checker.xml` | Checkstyle rules, read by the `maven-checkstyle-plugin` of [b3dgs-parent](https://github.com/b3dgs/b3dgs-parent) and by the Eclipse Checkstyle plugin |
| `checkstyle-header.txt` | License header every Java file starts with |
| `checkstyle-suppressions.xml` | Files and checks left out of the rules |
| `eclipse-formatter.xml`, `eclipse-cleanup.xml` | Java formatter and clean-up profiles to import in Eclipse |
| `eclipse-dictionary.txt` | User dictionary of the Eclipse spelling check |
| `lifecycle-mapping-metadata.xml` | Workspace lifecycle mappings of the Maven integration of Eclipse (m2e) for the plugin goals it does not know |

## Usage

A project that inherits `b3dgs-parent` needs nothing else: the parent gives this artifact to its checkstyle plugin. The rules are written for the Checkstyle version the parent declares.
