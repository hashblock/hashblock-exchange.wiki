## Prerequisites
We use docker images for development so the definitions below assume Docker and Docker Compose have been installed.

Clone the sawtooth-core repo and clone this repo to the following folders.

```
repos/sawtooth-core
repos/sawtooth-eventchain
```

Build the sawtooth-core python components.

```bash
cd ~/sawtooth-core
bin/build_all -l python
```

### Docker for Windows (D4W) and Windows Subsystem for Linux (WSL)
WSL and D4w do not agree on the path structure. WSL ads /mnt to a folder path (e.g. /mnt/c) and D4W only understand folders that start with /<drive> e.g. /c. Add the following to your ~/.bashrc file to fix this problem. You do need to provide your password.

```bash
export DOCKER_HOST='tcp://0.0.0.0:2375'
export PATH=$PATH:~/bin

# mount /mnt/c to /c if not already done
if [ ! -d "/c" ] || [ ! "$(ls -A /c)" ]; then
  echo "Requiring root password to $(tput setaf 6)mount --bind /mnt/c /c$(tput sgr 0)"
  sudo mkdir -p /c
  sudo mount --bind /mnt/c /c
fi

# Change from /mnt/c/... to /c/...
if [ "$(pwd | cut -c -7)" == "/mnt/c/" ]; then
  cd "$(pwd | cut -c 5-)"
fi

# Provide docker for bash and docker-compose
docker() {
  docker.exe "$@"
}
```
## Build

Run the following build command from the root folder. This will build the sawtooth-dev-python image and the sawtooth-units-tp image. The build will also create a container from the sawtooth-dev-python image and run build_python in the container to generate python protobuf files.

```bash
bin/build_all
```

## Composing and running a sawtooth validator and units transaction processor network

The following uses the `docker-dev-units.yaml` to compose a network of services for units transaction family development. The `units-tp` image mounts the source code on the host machine and includes the `pudb` debugger. This allows code inspection and problem solving with any changes to the source are save to the host machine.

```bash
;
; To initiate the setup of the units-tp image and bring up the network
;

cd ~/sawtooth-eventchain
docker-compose -f docker/compose/sawtooth-dev-units.yaml up

;
; docker image construction messages ommited
;

; After a few seconds of setting up the containers, the network will be brought up and 
; the screen will start to display various sawtooth component log messages. Towards 
; the end of the initial startup messages you will something similar to the following 
; indicating a succesful setup:

sawtooth-validator-local | [2018-02-01 04:28:20.217 INFO     processor_handlers]
registered transaction processor: connection_id=ee6cae15e2858c44a3f6de61e14b33ca
36dc1b437c39b64ff1f97c0b9909671741f67a5aae77081acd8bd080701bf4eb096f6cad0096b533
bed3442cc8a10147, family=sawtooth_uom, version=1.0, namespaces=['000000']
```

Subsequent executions will not take as long to initialize unless you change the sawtooth-uom docker configuration.

Any of the running components can be shelled into from additional bash shell windows:

```bash
; Shell into the running units transaction processor container and open
; to /project/sawtooth-eventchain

docker exec -it uom-processor bash
root@2fd6faa664fc:/project/sawtooth-eventchain#

; In another bash shell for the uom-shell image, open
; to /project/sawtooth-units

docker exec -it uom-shell bash
root@0be7c748eae3:/devprj/sawtooth-uom#

```

To stop the processing, exit out of any shelled images, return to the composition window and type Ctrl+C in the shell you started it from. When the shutdown completes clean up the docker-compose artifacts

```bash
; To stop the processing type Ctrl+C in the shell you started it from. 
; When the shutdown completes clean up the docker-compose artifacts

docker-compose -f ./docker-dev-compose.yaml down
```

### sawtooth-core repository

The core repo is the source for compiling the SDK. It would seem this
step may be optional as the sdk pacages are available from Python package
repositories.

1. Clone the latest `sawtooth-core` repository
2. Go to the root directory of the repo `cd ~\sawtooth-core`
3. At a minimum do `bin\build_all -l python`