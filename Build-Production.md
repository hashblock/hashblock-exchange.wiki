## Overview

For the hashblock transaction processors (TP):

1. hashblock-resource-tp
2. hashblock-units-tp
3. hashblock-match-tp

We leverage the automated build capability of docker hub that detects new pushes to the github repo and runs `docker build ....` for each of the above listed dockerfiles.

These builds are tagged as `:latest` and are referenced by the production node yaml compose files.



Clone the sawtooth-core and hashblock-exchange repos:

```bash
$ git clone https://github.com/hyperledger/sawtooth-core.git
$ git clone https://github.com/hashblock/hashblock-exchange.git
```

## Build Locally

To build these images for local testing, assuming you've cloned the hashblock/hashblock-exchange repo from github:

```bash
cd hashblock-exchange
bin/build_distro
```
