3 parts to docker
engine, swarm and compose. latest docker release adds many swarm features to engine.

[engine user guide](https://docs.docker.com/engine/userguide/)

[dockerfiles](https://docs.docker.com/engine/reference/builder/) are scripts for building new images. they start with a base image (like ubuntu) and you add in commands to prepare your image (install dependencies, scripts to run code, etc)

[swarm mode (swarm in engine)](https://docs.docker.com/engine/swarm/) basically is the ability to use one or more engines as swarm "masters" and then additional engines as slave nodes. You tell the master to run images and it schedules them across all the nodes. 

[engine remote api](https://docs.docker.com/engine/reference/api/docker_remote_api_v1.25/#/3-9-services) allows you to connect to a docker engine over a unix socket and control it with a REST api.

[swarm tutorial](https://docs.docker.com/engine/swarm/swarm-tutorial/)