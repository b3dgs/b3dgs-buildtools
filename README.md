# B3DGS Build Tools

[![Build](https://img.shields.io/github/actions/workflow/status/b3dgs/b3dgs-buildtools/ci-cd.yml?branch=main&label=build&logo=github)](https://github.com/b3dgs/b3dgs-buildtools/actions/workflows/ci-cd.yml?query=branch%3Amain)
[![Version](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fb3dgs%2Fb3dgs-buildtools%2Fmain%2Fpom.xml&query=%2F*%5Blocal-name%28%29%3D%27project%27%5D%2F*%5Blocal-name%28%29%3D%27version%27%5D&label=version&color=yellow)](https://github.com/b3dgs/b3dgs-buildtools/releases)
[![Maven Central](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-buildtools/badge.svg)](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-buildtools)
[![License](https://img.shields.io/github/license/b3dgs/b3dgs-buildtools)](LICENSE)

[![Quality gate](https://img.shields.io/sonar/quality_gate/b3dgs_b3dgs-buildtools?server=https%3A%2F%2Fsonarcloud.io&logo=sonarqubecloud)](https://sonarcloud.io/summary/overall?id=b3dgs_b3dgs-buildtools)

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
