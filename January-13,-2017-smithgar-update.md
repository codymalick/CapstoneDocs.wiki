# Progress
I got my dev accounts set up on the NUCs. We met up and worked on getting Ciao set up.

# Issues
We are unable to fetch remote docker images from docker.io because of a certificate error. For example, trying to fetch the Cio setup image results in the following error:
```
garrett@fw-dear205-ciao-nuc0 ~ $ docker pull clearlinux/ciao-deploy
Using default tag: latest
Pulling repository docker.io/clearlinux/ciao-deploy
Error while pulling image: Get https://index.docker.io/v1/repositories/clearlinux/ciao-deploy/images: x509: certificate signed by unknown authority

```

At the time of writing this `swupd` reports our software is up to date.
```
swupd-client software update 3.7.4
   Copyright (C) 2012-2016 Intel Corporation

Attempting to download version string to memory
Update started.
Version on server (12680) is not newer than system version (12680)
Update complete. System already up-to-date at version 12680

```

Ciao has a nice automated setup utility that is run using docker. With docker down we can not use that. We were also planning on running the network analysis tools for latency and bandwidth measurement in docker containers. Docker not functioning is a blocker for us.

# Next Steps
* Gather network performance metrics for latency and bandwidth between nodes on the SDN.
* Implementation.