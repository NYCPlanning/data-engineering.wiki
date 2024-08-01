We have 5 docker images

**base** - image with python installed, our standard command line utilities installed, and (currently) my forked gdal installed. This was created because we needed my gdal fork due to a bug in 3.8 (which seems maybe fixed now - 3.9.1 has resolved this bug but has changed api just slightly, breaking `library`), and it takes a long time to build gdal from source, so it made sense to create a "base" image that rarely gets updated.

base feeds into 3 of our other four images. Let's call these our "production" images

- **build-base**: base image, with python packages needed for build and dcpy installed
- **build-geosupport**: ", geosupport desktop and python installed
- **dev**: ", with tools like sqlfluff, black, mypy, etc. Used for dev container and running tests

Then we also have **docker-geosupport**. This is a bare container with python and geosupport. This is potentially slightly more public-facing. It doesn't pull from build base, nor do we build "dev" versions of it.

### Motivation
In #390 I added some logic to build our three "production" images as part of PR tests when relevant code changes have occured, to allow testing of logic with new python requirements (or other changes to production environment). However, at some point I pulled out our "base" image so that we didn't have to build gdal from source each time we built one of these images. Our "base" image seemed static enough, so for the time I simply did not add any functionality for using a dev "base" image. 

The downside of course is that this makes isolated testing of things like #950 (or bumping gdal versions, etc) tough.

### Changes

Basically, there's a bit of a decision tree now when we have a pr test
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

In terms of practical changes, this meant
- modifying logic in `docker` folder to put all "base" image-related logic in its own folder, so that we can tell from path-filter changes if changes to the base image have occured
- tweaking the test action to follow our decision tree

[Passing action building all dev images](https://github.com/NYCPlanning/data-engineering/actions/runs/9681237466)
[Passing action using existing dev images](https://github.com/NYCPlanning/data-engineering/actions/runs/9680828784)
[Passing action using existing base, rebuilding other images](https://github.com/NYCPlanning/data-engineering/actions/runs/9680997604)

[Line in build](https://github.com/NYCPlanning/data-engineering/actions/runs/9680997604/job/26710565996#step:4:272) showing that dev non-base images pull from correctly supplied base image tag