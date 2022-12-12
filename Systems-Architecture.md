# Introduction

This page documents the evolution of tagbase-server and associated services a.k.a [system architecture](https://www.mitre.org/publications/systems-engineering-guide/se-lifecycle-building-blocks/system-architecture). This serves the following purposes
* assists in understanding how the deployment may have changed (gotten more complex) over time
* provides guidance on how tagbase-server is physcially deployed into target environments e.g. Docker Swarm, Kubernetes, AWS EKS, etc.

# Architecture diagrams for the docker composition

[jalvesnicacio/descriptors-diagrams](https://github.com/jalvesnicacio/descriptors-diagrams) very conveniently provides a mechanism to create system architecture diagrams from docker-compose files. The diagram below represents the tagbase-server system architecture as of `v0.3.0`.

![tagbase-server system architecture](https://user-images.githubusercontent.com/1165719/154856251-a775ba86-a950-472e-b686-150306b012e9.png)

N.B. This diagram was generated using [docker-compose-diagram](https://github.com/skonik/docker-compose-diagram).
```bash
brew install graphviz
pip3 install docker-compose-diagram
compose-diagram --file docker-compose.yml --direction=TB --nodesep=1.5
```
The file is then written to `docker-compose.png`.