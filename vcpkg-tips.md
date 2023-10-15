# Overview

# Concept

## Baselines
Baselines define a global version floor for what versions will be considered. This enables top-level manifests to keep the entire graph of dependencies up-to-date without needing to individually specify direct ["version>="](https://learn.microsoft.com/en-us/vcpkg/users/versioning#version-gte) constraints.

Every configured registry has an associated baseline. For manifests that don't configure any registries, the ["builtin-baseline"](https://learn.microsoft.com/en-us/vcpkg/reference/vcpkg-json#builtin-baseline) field defines the baseline for the built-in registry. 

If a manifest does not configure any registries and does not have a "builtin-baseline", the install operates according to the Classic mode algorithm and ignores all versioning information.

Baselines, like other registry settings, are ignored from ports consumed as a dependency. If a minimum version is required during transitive version resolution the port should use ["version>="](https://learn.microsoft.com/en-us/vcpkg/users/versioning#version-gte).

# Reference
* https://learn.microsoft.com/en-us/vcpkg/consume/lock-package-versions