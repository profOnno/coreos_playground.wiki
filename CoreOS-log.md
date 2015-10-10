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
```
docker run -ti --rm --net host --cap-add NET_ADMIN --privileged profonno/shorewall start
```
Its the same as the [jess/shorewall](https://hub.docker.com/r/jess/shorewall/) docker image.

Now it doesn't work anymore ):
```
Error response from daemon: Cannot start container http80: iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 80 -j DNAT --to-destination 172.17.0.7:8080 ! -i docker0: iptables: No chain/target/match by that name.
 (exit status 1)
Error: failed to start containers: [http80]
```
checking the tables...
```
Chain INPUT (policy DROP)
target     prot opt source               destination         
~comb0     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            
dynamic    all  --  anywhere             anywhere             ctstate INVALID,NEW,UNTRACKED
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
ACCEPT     udp  --  anywhere             anywhere             udp dpts:bootps:bootpc
tcpflags   tcp  --  anywhere             anywhere            
DROP       tcp  --  anywhere             anywhere             ctstate INVALID
Drop       all  --  anywhere             anywhere            
DROP       all  --  anywhere             anywhere            

Chain FORWARD (policy DROP)
target     prot opt source               destination         
~comb0     all  --  anywhere             anywhere            
dynamic    all  --  anywhere             anywhere             ctstate INVALID,NEW,UNTRACKED
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
tcpflags   tcp  --  anywhere             anywhere            
net-dock   all  --  anywhere             anywhere            

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain Drop (2 references)
target     prot opt source               destination         
           all  --  anywhere             anywhere            
DROP       all  --  anywhere             anywhere             ADDRTYPE match dst-type BROADCAST
DROP       all  --  anywhere             anywhere             ADDRTYPE match dst-type MULTICAST
DROP       all  --  anywhere             anywhere             ADDRTYPE match dst-type ANYCAST
ACCEPT     icmp --  anywhere             anywhere             icmp fragmentation-needed /* Needed ICMP types */
ACCEPT     icmp --  anywhere             anywhere             icmp time-exceeded /* Needed ICMP types */
DROP       all  --  anywhere             anywhere             ctstate INVALID
DROP       udp  --  anywhere             anywhere             multiport dports epmap,microsoft-ds /* SMB */
DROP       udp  --  anywhere             anywhere             udp dpts:netbios-ns:netbios-ssn /* SMB */
DROP       udp  --  anywhere             anywhere             udp spt:netbios-ns dpts:1024:65535 /* SMB */
DROP       tcp  --  anywhere             anywhere             multiport dports epmap,netbios-ssn,microsoft-ds /* SMB */
DROP       udp  --  anywhere             anywhere             udp dpt:1900 /* UPnP */
DROP       tcp  --  anywhere             anywhere             tcp flags:!FIN,SYN,RST,ACK/SYN
DROP       udp  --  anywhere             anywhere             udp spt:domain /* Late DNS Replies */

Chain dynamic (3 references)
target     prot opt source               destination         

Chain logdrop (0 references)
target     prot opt source               destination         
DROP       all  --  anywhere             anywhere            

Chain logflags (5 references)
target     prot opt source               destination         
LOG        all  --  anywhere             anywhere             LOG level info ip-options prefix "Shorewall:logflags:DROP:"
DROP       all  --  anywhere             anywhere            

Chain logreject (0 references)
target     prot opt source               destination         
DROP       all  --  anywhere             anywhere             ADDRTYPE match src-type BROADCAST
DROP       all  --  base-address.mcast.net/4  anywhere            
DROP       igmp --  anywhere             anywhere            
REJECT     tcp  --  anywhere             anywhere             reject-with tcp-reset
REJECT     udp  --  anywhere             anywhere             reject-with icmp-port-unreachable
REJECT     icmp --  anywhere             anywhere             reject-with icmp-host-unreachable
REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited

Chain net-dock (1 references)
target     prot opt source               destination         
DROP       tcp  --  anywhere             anywhere             ctstate INVALID
DROP       udp  --  anywhere             anywhere             ctstate INVALID
Drop       all  --  anywhere             anywhere            
DROP       all  --  anywhere             anywhere            

Chain sha-lh-512c1810edbfb9feb972 (0 references)
target     prot opt source               destination         

Chain sha-rh-b6730feb0cfb0de4b2ee (0 references)
target     prot opt source               destination         

Chain shorewall (0 references)
target     prot opt source               destination         
           all  --  anywhere             anywhere             recent: SET name: %CURRENTTIME side: source mask: 255.255.255.255

Chain tcpflags (3 references)
target     prot opt source               destination         
logflags   tcp  --  anywhere             anywhere            [goto]  tcp flags:FIN,SYN,RST,PSH,ACK,URG/FIN,PSH,URG
logflags   tcp  --  anywhere             anywhere            [goto]  tcp flags:FIN,SYN,RST,PSH,ACK,URG/NONE
logflags   tcp  --  anywhere             anywhere            [goto]  tcp flags:SYN,RST/SYN,RST
logflags   tcp  --  anywhere             anywhere            [goto]  tcp flags:FIN,SYN/FIN,SYN
logflags   tcp  --  anywhere             anywhere            [goto]  tcp spt:0 flags:FIN,SYN,RST,ACK/SYN

Chain ~comb0 (2 references)
target     prot opt source               destination         
dynamic    all  --  anywhere             anywhere             ctstate INVALID,NEW,UNTRACKED
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
tcpflags   tcp  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere         
```
hmmm... `sudo iptables -t nat -N DOCKER` adds the target. I can start the container but it doesn't work cause I need to setup the shorewall to accept ports.