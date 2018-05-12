
The hashblock-exchange repo is equiped with batteries for a quick start and demonstration of value.

Note: If you are a Windows user, see [Windows Users](https://github.com/hashblock/hashblock-exchange/wiki/Build-Locally)

## 1. Download the hashblock-exchange Github repository:

```bash
$ git clone https://github.com/hashblock/hashblock-exchange.git
```

## 2. Build the hashblock-exchange system

Build the hashblock administrative, REST and hashblock TP family docker images. The build will also generates the necessary python protobuf files. To begin, change to the root of the hashblock-exchange repo root directory on your machine and:

```bash
$ bin/build_all
```

