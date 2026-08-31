# Cloud Agent base image for CinemAIRecommender.
#
# The project is a Hypermodern-Python (cookiecutter) CLI managed with Poetry and
# Nox. Its pinned poetry.lock targets Python 3.7-3.10, and 3.10 is the canonical
# interpreter used by the Nox sessions (noxfile.py `python_versions[0]`). The
# stock Cloud Agent image only ships Python 3.12, which cannot build the aged
# locked dependencies (e.g. PyYAML 6.0), so this image provides Python 3.10 via
# the deadsnakes PPA and installs Poetry + Nox as isolated pipx tools.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# System packages and the project's canonical Python 3.10 interpreter.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        build-essential \
        software-properties-common \
    && add-apt-repository -y ppa:deadsnakes/ppa \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        python3.10 \
        python3.10-venv \
        python3.10-dev \
        python3.10-distutils \
        pipx \
    && rm -rf /var/lib/apt/lists/*

# ubuntu:24.04 ships a non-root `ubuntu` user (uid 1000); run tooling as it so
# the layout matches how the Cloud Agent executes commands.
USER ubuntu
ENV HOME=/home/ubuntu
ENV PATH=/home/ubuntu/.local/bin:$PATH

# Poetry and Nox live in isolated pipx venvs so they never pollute the project
# virtualenv or the system site-packages. Poetry is pinned to 1.7.1 (the version
# this project targets) which keeps `poetry export` built in for nox-poetry and
# avoids the poetry.dev-dependencies deprecation noise.
RUN pipx install "poetry==1.7.1" \
    && pipx install nox \
    && pipx inject nox nox-poetry
