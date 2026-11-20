Welcome to Data Engineering at DCP! This guide is intended to help you get you set up to contribute to our codebase.

# Code

This repository is our primary location for code, issues, and automated workflows.
1. If you don't already have a Github account, create one, and have a team member add you to the NYCPlanning organization. You can either use a personal account to link to the organization or make one for DCP purposes (some of us on the team do each).
2. [Generate SSH Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and add your key to Github account.
3. [Clone the repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
4. Copy `example.env` to `.env` in the local `data-engineering` directory and fill in the values. Most of them are in 1Password. The dev container loads `.env` when it starts (see Docker).

# Tools

## VSCode
Most developers at DCP use [VSCode](https://code.visualstudio.com/download)

Definite extensions to install:
- Python
- Dev Containers
- Pylance
- Docker

Other potentially useful ones
- Jupyter
- GitLens
- CodeRunner
- Rainbow CSV
- Data Wrangler
- power user for dbt

## 1password
We store secrets, credentials, etc in 1password. Talk to a teammate to get set up

## Other Tools
### Required
- [Docker](https://docs.docker.com/get-docker/)
- [DBeaver](https://dbeaver.io/download/)
- [Cyberduck](https://cyberduck.io/download/)

### Recommended
- [Homebrew](https://brew.sh/) if on mac
- [uv](https://docs.astral.sh/uv/) for Python version and package management
- [IPython](https://ipython.org/install.html)
  - If running notebooks in VSCode, extensions can take care of install/setup
- [Postgres](https://www.postgresql.org/download/) or [Postgres.app](https://postgresapp.com/downloads.html)
- [QGIS](https://qgis.org/en/site/)
- [GeoLibre](https://geolibre.app/)

## Docker
The simplest way to develop and run pipelines locally is using a [dev container](https://code.visualstudio.com/docs/devcontainers/containers). This is a dockerized environment that VSCode can connect to. While it's an effective way to simply set up a complete, production-ready environment (and ensure that code runs the same locally as it does on the cloud), it's also often less performant than running locally outside of a container. For now though, it's certainly still the best place to start (and generally we try to avoid running computationally expensive jobs on our own machines anyways).

All files needed for the container are stored in the `data-engineering/.devcontainer/` directory: 

* `Dockerfile` describes how to build "initial" image for our container. It's largely setting variables that VS Code expects to run in the container properly.
* `docker-compose.yml` describes our `de` container, plus a local `postgis` database and an `sftp-server` that the integration tests use. It builds from the `Dockerfile`, mounts the repo into the container, and exposes a port for running streamlit.
* `devcontainer.json` is specifically used to create our `dev` container in **VSCode**. We don't need this file if we create `dev` container from a terminal. It handles things like expected extensions for VSCode while running in the container, commands that should be run before or after starting the container, etc.

There are (at least) 2 ways to spin up the container:
* From VSCode (which also will then run VS Code within the container):
    * Open VSCode
    * Open the cloned `data-engineering` directory 
    * VSCode will detect an existing container config file. Click on "Reopen in Container":
    ![Alt text](./images/image.png)
    * VSCode may ask for a passphrase associated with your Github SSH key:
    ![Alt text](./images/image-1.png)
    *If you don't remember the passphrase but saved the it in the Keychain Access app upon creation, you can find the password in the app.*

    * If the container was started successfully, the page will look like this:
![Alt text](./images/image-2.png)

* From terminal:
    * navigate to `data-engineering/.devcontainer/` directory
    * run command `docker-compose up (-d)`. This command will use existing `.yml` file to set up the container. With `-d`, it will keep running in the background
    * if you go this route, you can run VS Code outside of the container or within. Both have advantages - inside the container, you can see performance issues. However, outside the container, you need just a little more decoration around running commands inside the container.
    * Running `docker exec -ti de bash` open a terminal prompt in it.
