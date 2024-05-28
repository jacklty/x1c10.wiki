~~~
syswrapper.sh restore-default & set-default &
set-inform https://192.168.1.193:8443/inform
~~~

Controller on RPI3
- https://docs.linuxserver.io/images/docker-unifi-network-application/#supported-architectures
  ~~~
  docker pull linuxserver/unifi-network-application:arm64v8-latest
  ~~~
- monogodb on RPI 3 or 4
  - monogodb has stopped the support of arm64 v8.0 (but not rpi 5 as it is arm64 v8.2)
  - https://github.com/themattman/mongodb-raspberrypi-binaries
  - https://github.com/themattman/mongodb-raspberrypi-docker
    - replace with "FROM ghcr.io/linuxserver/baseimage-ubuntu:jammy" (very light)

~~~
# Using wget assumes network connection. Can also copy with USB.
$ mkdir ~/mdb-binaries && cd ~/mdb-binaries
$ wget https://github.com/themattman/mongodb-raspberrypi-binaries/releases/download/r7.0.8-rpi-unofficial/mongodb.ce.pi4.r7.0.8.tar.gz
$ tar xzvf mongodb.ce.pi4.r7.0.8.tar.gz # Decompress tarball

# Prepare MongoDB data & log directories
$ mkdir -p /data/db/test_db
$ touch /data/db/test_db/mongod.log
$ sudo chown -R ${USER}:${USER} /data

# Run & Configure MongoDB Standalone Local Server
$ ./mongod --dbpath /data/db/test_db --fork --logpath /data/db/test_db/mongod.log --port 28080
$ ./mongo --port 28080 # run queries!
~~~