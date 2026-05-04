Welcome to Data Engineering at DCP! This guide is intended to help you get you set up to contribute to our codebase.

# Code
This repository is our primary location for code, issues, and automated workflows.
1. If you don't already have a Github account, create one, and have a team member add you to the NYCPlanning organization. You can either use a personal account to link to the organization or make one for DCP purposes (some of us on the team do each).
2. [Generate SSH Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and add your key to Github account.
3. [Clone the repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
4. Create a `.env` file in the local `data-engineering` directory. Add environment variables to the `.env` file; they will be used when creating a Docker `dev` container (see docker). A few others are included, but the basic ones needed for most of our pipelines are

    ```
    BUILD_ENGINE
    AWS_S3_ENDPOINT
    AWS_SECRET_ACCESS_KEY
    AWS_ACCESS_KEY_ID
    ```

    Most of the relevant secrets can be found in 1password.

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
- [IPython](https://ipython.org/install.html)
  - If running notebooks in VSCode, extensions can take care of install/setup
- [Postgres](https://www.postgresql.org/download/) or [Postgres.app](https://postgresapp.com/downloads.html)
- [QGIS](https://qgis.org/en/site/)

## Tools that are less used or being phased out
- R
- Poetry (Python package manager)

# Environment
This section describes general workflow how to run code (qa app, data pipeline, etc) locally

## Option 1 - Docker
The simplest way to develop and run pipelines locally is using a [dev container](https://code.visualstudio.com/docs/devcontainers/containers). This is a dockerized environment that VSCode can connect to. While it's an effective way to simply set up a complete, production-ready environment (and ensure that code runs the same locally as it does on the cloud), it's also often less performant than running locally outside of a container. For now though, it's certainly still the best place to start (and generally we try to avoid running computationally expensive jobs on our own machines anyways).

All files needed for the container are stored in the `data-engineering/.devcontainer/` directory: 

* `Dockerfile` describes how to build "initial" image for our container. It's largely setting variables that VS Code expects to run in the container properly.
* `docker-compose.yml` describes how to set up our `dev` container. It also specifies that we need to build from the `Dockerfile` prior to initiating the container. We used to specify a postgres service as well, but have moved in favor of using a lighter-weight container and connecting to our persisted cloud dbs even when running locally. Now, this mainly is exposing a port for running streamlit from inside the container and making sure volumes are properly mounted.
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

## Option 2 - manual setup

Outside of a dev container, we use [uv](https://docs.astral.sh/uv/) for Python version and package management.

### Install uv

- macOS and Linux
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- Windows (new DCP laptops)
  ```bash
  winget install --id=astral-sh.uv  -e
  ```
- Windows (old DCP desktop PCs)
  ```bash
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

> [!NOTE]
> If prompted by uv, run `uv tool update-shell` to ensure the `PATH` includes necessary files.

### Manage Python versions

> [!WARNING]
> Without installing uv-managed Python interpreters, uv will use any interpreters it finds on the machine. This may cause issues, especially on Windows.

```bash
uv python list
uv python install 3.13
```

### Install system dependencies

#### Mac

With homebrew, install:
- `gdal` - the same version as in `admin/run_environment/requirements.txt` if possible. If not, edit the `gdal` version in that file to align with the version returned from running `gdalinfo --version`
- postgres (latest version)

#### Windows

With **Conda** (Miniconda/Anaconda) in a **Git Bash** terminal, install `gdal` from the conda-forge channel to ensure PostGIS support:

```bash
conda install -c conda-forge gdal libgdal libgdal-pg
```

Install [PostgreSQL](https://www.postgresql.org/download/windows/) using the latest Windows installer.

*(Optional)* — expose the PostgreSQL CLI tools to your shell:

```bash
echo 'export PATH="$PATH:/c/Program Files/PostgreSQL/17/bin"' >> ~/.bashrc
source ~/.bashrc
```

Fix psql encoding (UTF-8) — the Windows psql client defaults to WIN1252, but our dumps are UTF-8:

```bash
# Option 1 — shell-level (add to ~/.bashrc or ~/.bash_profile)
export PGCLIENTENCODING=UTF8
```

```bash
-- Option 2 — psql-level (add to ~/.psqlrc)
SET client_encoding = 'UTF8';
```

### Set up a virtual environment

- macOS and Linux
  ```bash
  uv venv --python 3.13
  source .venv/bin/activate
  ```
- Windows
  ```bash
  uv venv --python 3.13
  .venv\Scripts\activate
  ```

### Install this repo's packages

```bash
python -m pip install --requirement ./admin/run_environment/requirements.txt
python -m pip install --editable . --constraint ./admin/run_environment/constraints.txt
```

### Managing packages with uv

When adding or updating packages in a project, our preferred workflow is:
1. List required packages in a `requirements.in`
2. Compile them to a pinned `requirements.txt` via uv
3. Install from `requirements.txt`

```bash
# Compile
uv pip compile requirements.in --output-file requirements.txt

# Install
uv pip sync requirements.txt
```

Use the `--upgrade` flag to update pinned versions:

```bash
uv pip compile --upgrade requirements.in --output-file requirements.txt
```

Confirm the active environment and its packages:

```bash
which python
uv pip list
```

Do check in `requirements.in` and `requirements.txt`. Don't check in your virtual environment — make sure the folder is in `.gitignore`.## Option 2 - manual setup

Outside of a dev container, we use [uv](https://docs.astral.sh/uv/) for Python version and package management.

### Install uv

- macOS and Linux
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- Windows (new DCP laptops)
  ```bash
  winget install --id=astral-sh.uv  -e
  ```
- Windows (old DCP desktop PCs)
  ```bash
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

> [!NOTE]
> If prompted by uv, run `uv tool update-shell` to ensure the `PATH` includes necessary files.

### Manage Python versions

> [!WARNING]
> Without installing uv-managed Python interpreters, uv will use any interpreters it finds on the machine. This may cause issues, especially on Windows.

```bash
uv python list
uv python install 3.13
```

### Install system dependencies

#### Mac

With homebrew, install:
- `gdal` - the same version as in `admin/run_environment/requirements.txt` if possible. If not, edit the `gdal` version in that file to align with the version returned from running `gdalinfo --version`
- postgres (latest version)

#### Windows

With **Conda** (Miniconda/Anaconda) in a **Git Bash** terminal, install `gdal` from the conda-forge channel to ensure PostGIS support:

```bash
conda install -c conda-forge gdal libgdal libgdal-pg
```

Install [PostgreSQL](https://www.postgresql.org/download/windows/) using the latest Windows installer.

*(Optional)* — expose the PostgreSQL CLI tools to your shell:

```bash
echo 'export PATH="$PATH:/c/Program Files/PostgreSQL/17/bin"' >> ~/.bashrc
source ~/.bashrc
```

Fix psql encoding (UTF-8) — the Windows psql client defaults to WIN1252, but our dumps are UTF-8:

```bash
# Option 1 — shell-level (add to ~/.bashrc or ~/.bash_profile)
export PGCLIENTENCODING=UTF8
```

```bash
-- Option 2 — psql-level (add to ~/.psqlrc)
SET client_encoding = 'UTF8';
```

### Set up a virtual environment

- macOS and Linux
  ```bash
  uv venv --python 3.13
  source .venv/bin/activate
  ```
- Windows
  ```bash
  uv venv --python 3.13
  .venv\Scripts\activate
  ```

### Install this repo's packages

```bash
python -m pip install --requirement ./admin/run_environment/requirements.txt
python -m pip install --editable . --constraint ./admin/run_environment/constraints.txt
```

### Managing packages with uv

When adding or updating packages in a project, our preferred workflow is:
1. List required packages in a `requirements.in`
2. Compile them to a pinned `requirements.txt` via uv
3. Install from `requirements.txt`

```bash
# Compile
uv pip compile requirements.in --output-file requirements.txt

# Install
uv pip sync requirements.txt
```

Use the `--upgrade` flag to update pinned versions:

```bash
uv pip compile --upgrade requirements.in --output-file requirements.txt
```

Confirm the active environment and its packages:

```bash
which python
uv pip list
```

Do check in `requirements.in` and `requirements.txt`. Don't check in your virtual environment — make sure the folder is in `.gitignore`.
