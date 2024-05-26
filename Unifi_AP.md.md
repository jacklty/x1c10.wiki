~~~
syswrapper.sh restore-default & set-default &
set-inform https://192.168.1.193:8443/inform
~~~

Controller on RPI3
- https://docs.linuxserver.io/images/docker-unifi-network-application/#supported-architectures
  ~~~
  docker pull linuxserver/unifi-network-application:arm64v8-latest
  ~~~