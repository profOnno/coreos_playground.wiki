#Log:

## 9 okt 2015
Got myself a new vps@tilaa.com, after some clicking and a cup of coffee... It's there..
the specs:

2048 MB
20 GB SSD
2 × 2.4 Ghz @ 60%
CoreOS 766.3.0

I've already played with Docker sometime and I like it. This VPS will be dedicated to pump.io for testing and maybe adding blogging and a forum.

Interesting reading: 
[Is docker safe for production](http://container-solutions.com/is-docker-safe-for-production/)
[Docker security admin controls](http://container-solutions.com/docker-security-admin-controls-2/)
Don't know if they are obsolete when using the CoreOS but probably will find out.

So after logging in to my new CoreOS using ssh.
`docker --version`
returns:
`Docker version 1.7.1, build 2c2c52b-dirty`
`docker ps` returns only the ps header as expected.
Moving on, since I've already got the basics of docker, but only run them manually and 'baby sit' them. I turned my eye on [Getting started with systemd](https://coreos.com/docs/launching-containers/launching/getting-started-with-systemd/). `ls /etc/systemd/system` returns nothing, lets change that.

...copying the hello.service from the 'lets get started'...and testing it... well the output is the same as predicted on the 'Getting started..' guide. So, hurray it worked.

Gathering information from..[Introduction to coreos fleet etcd and flannel](http://www.roblayton.com/2015/07/introduction-to-coreos-fleet-etcd-and.html). Quick memdump: 'make a virtual pump user in a container for load testing on a pump-server'. Reading on: [Setting up coreos cluster with fleet](http://www.roblayton.com/2015/07/setting-up-coreos-cluster-with-fleet.html). So with vagrant and CoreOS, you can start a fleet... I wont need that at the moment.

Hmmm after searching howto use tmux in CoreOS, I learned a CoreOS stays CoreOS, so no tmux on CoreOS. If you want tmux, make a container with tmux in it.. Have to figure out if you can manage the host from a container. It kind of make sense you can't install packages in CoreOS, it's in the name stupid...

So toolbox... what is it. It's a [toolbox](https://github.com/coreos/toolbox), but uses fedora as default.
I'm gonna do the 'use a custom image' thing to make ubuntu-debootstrap the default. So after `vim ~/.toolboxrc` filling it with:
```
TOOLBOX_DOCKER_IMAGE=debian
TOOLBOX_DOCKER_TAG=jessie
```
I'm ready to try out the toolbox with Debian tools (more familiar with those).
```
apt-get update
apt-get install tmux
```

And on to [study tmux](https://danielmiessler.com/study/tmux/)

## 10 okt
Iptables after running 2 containers with ports 80->8080 and 8000->8080
```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         
DOCKER     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
ACCEPT     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain DOCKER (1 references) 
target     prot opt source               destination         
ACCEPT     tcp  --  anywhere             172.17.0.5           tcp dpt:http-alt
ACCEPT     tcp  --  anywhere             172.17.0.6           tcp dpt:http-alt
```
could have done the script in busybox but did use alpine as base... try to use it to setup up shorewall.
```
core@pumpio ~ $ docker ps
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                    NAMES
730a59feae15        alpine              "/bin/sh -c 'while t   4 minutes ago       Up 4 seconds        0.0.0.0:8000->8080/tcp   http8000            
25fad4028247        alpine              "/bin/sh -c 'while t   4 minutes ago       Up 2 minutes        0.0.0.0:80->8080/tcp     http80              
6b6ca6647e02        busybox             "/bin/sh -c 'while t   14 minutes ago      Up 14 minutes                                busybox1 
```