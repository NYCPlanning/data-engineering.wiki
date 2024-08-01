We have 5 docker images

**base** - image with python installed, our standard command line utilities installed, and (currently) my forked gdal installed. This was created because we needed my gdal fork due to a bug in 3.8 (which seems maybe fixed now - 3.9.1 has resolved this bug but has changed api just slightly, breaking `library`), and it takes a long time to build gdal from source, so it made sense to create a "base" image that rarely gets updated.

base feeds into 3 of our other four images. Let's call these our "production" images

- **build-base**: base image, with python packages needed for build and dcpy installed
- **build-geosupport**: ", geosupport desktop and python installed
- **dev**: ", with tools like sqlfluff, black, mypy, etc. Used for dev container and running tests

Then we also have **docker-geosupport**. This is a bare container with python and geosupport. This is potentially slightly more public-facing. It doesn't pull from build base, nor do we build "dev" versions of it.

### Dev Images (NOT dev containers!)

We maybe should have chosen a different word to avoid the confusion. These are not images that you use to build a dev container locally, but rather tags of our images _specific to dev/feature branches_

Dev images are built automatically as part of PR tests if relevant code changes have been made in the PR.

```mermaid
flowchart
1[Changes to base image in pr?] --Yes--> 2[Changes to base image since last push?]
1 --No--> 3[Use base:latest]
2 --Yes--> 11["Build and use base:dev-{branch}"]
3 --> 6[Changes to docker/python folders in pr?]
6 --No--> 7[Use build-geosupport/dev:latest]
6 --Yes--> 8[Changes to docker/python folders since last push?]
8 --No--> 9["Use existing build-geosupport/dev:dev-{branch}"]
8 --Yes--> 10["Build and use build-geosupport/dev:dev-{branch}"]
2 --No--> 4["Use existing base:dev-{branch}"]
4 --> 8
11 --> 8
```