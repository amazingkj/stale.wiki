# stale

A dependency version dashboard that scans your repositories and tracks outdated packages across multiple ecosystems.

## Overview

stale helps you keep track of outdated dependencies across all your repositories. It connects to your GitHub or GitLab organizations, scans for manifest files (package.json, pom.xml, build.gradle, go.mod), and shows you which packages need updating.

## Key Features

| Feature | Description |
|---------|-------------|
| **Multi-Source** | Connect multiple GitHub and GitLab organizations |
| **Multi-Ecosystem** | npm, Maven, Gradle, and Go modules |
| **Multi-Module** | Supports monorepos and multi-module projects |
| **Scheduled Scans** | Cron-based automatic scanning |
| **Ignore List** | Exclude specific packages from tracking |
| **CSV Export** | Export dependency data for reporting |
| **Dark Mode** | Light and dark theme support |

## Supported Package Managers

| Ecosystem | Manifest File | Registry |
|-----------|--------------|----------|
| npm | `package.json` | npmjs.com |
| Maven | `pom.xml` | Maven Central |
| Gradle | `build.gradle`, `build.gradle.kts` | Maven Central |
| Go | `go.mod` | pkg.go.dev |

## Pages

- [Installation](https://github.com/amazingkj/stale/wiki/Installation) - Docker and source installation
- [Configuration](https://github.com/amazingkj/stale/wiki/Configuration) - Environment variables and source setup
- [API Reference](https://github.com/amazingkj/stale/wiki/API-Reference) - REST API documentation
- [Development](https://github.com/amazingkj/stale/wiki/Development) - Contributing and development guide