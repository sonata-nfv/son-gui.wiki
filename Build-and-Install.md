# Installation

The Sonata GUI can be installed either as part of the Service Platform by executing the son-install script (recommended) or using the source code. 

## 1. Sonata Service Platform installation (recommended)
In order to proceed with the full installation of the Service Platform, you must follow the installation guide in  [son-install](https://github.com/sonata-nfv/son-install/wiki) repo.
    

## 2. Source code installation
### Prerequisites
Docker >= 1.13

### Get source code

    git clone https://github.com/sonata-nfv/son-gui.git

### Build docker containers

    cd son-monitor
    docker build -t sonata-gui .

### Run Sonata GUI

    docker run -d -p 80:80 sonata-gui

### NOTE:
From release v3.0, the GK api, the Monitoring Manager and GUI web server must be hosted on the same machine.  