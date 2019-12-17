## About The `dbab-docker`

- It is the new approach for `dbab` releases -- using `docker` images, i.e. the `dbab-docker`, instead of Distro specific packages.
- It is built on top of [`github.com/alatas/squid-alpine-ssl`](https://github.com/alatas/squid-alpine-ssl), with its source in `upstream` branch.
- Thus I'm keeping the source as kosher as possible to upstream, so that I can track it easily for update.
- Which means all my `dbab-docker` related doc would be in this [wiki](https://github.com/suntong/dbab-docker/wiki/).

## Releases

There is no public docker image releases yet, as it is only the `squid` server part that is covered so far, but I've been using it for nearly half a year now , as of December 2019, and think it is quit stable. You can build it from source if you know how (`docker build -t dbab-docker .`). I will be working on putting more features, and the docker image releases once I find some time.


## Misc

PS. a few words why this repo doesn't show that it is a fork of [`github.com/alatas/squid-alpine-ssl`](https://github.com/alatas/squid-alpine-ssl):

- The `master` branch is my own changes, for my own purpose, i.e., the `dbab-docker`. 
- However, if I keep the linkage between my fork and original repo, then each commit to my own repo will show up in upstream as candidate PR.
- This will confuse a lot of people knowing only `docker-squid` but not `dbab-docker`.