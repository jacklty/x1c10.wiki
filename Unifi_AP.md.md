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