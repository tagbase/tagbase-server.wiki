# Introduction

This page documents the evolution of tagbase-server and associated services a.k.a [system architecture](https://www.mitre.org/publications/systems-engineering-guide/se-lifecycle-building-blocks/system-architecture). This serves the following purposes
* assists in understanding how the deployment may have changed (gotten more complex) over time
* provides guidance on how tagbase-server is physcially deployed into target environments e.g. Docker Swarm, Kubernetes, AWS EKS, etc.

# Architecture diagrams for the docker composition

[jalvesnicacio/descriptors-diagrams](https://github.com/jalvesnicacio/descriptors-diagrams) very conveniently provides a mechanism to create system architecture diagrams from docker-compose files. The diagram below represents the tagbase-server system architecture as of `v0.3.0`.

 