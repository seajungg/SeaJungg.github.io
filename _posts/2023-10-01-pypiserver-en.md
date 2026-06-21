---
layout: post
title: "Setting Up a Private pip Repository"
category: done
lang: en
ref: pypiserver
---

Prerequisites
-
- An AWS EC2 instance with Docker installed

Installation
-
- Followed the instructions at the link below.
- https://hub.docker.com/r/pypiserver/pypiserver

Next Steps
-
- Create an account
- Verify that the port is accessible
- Write a guide for clients on how to upload packages

Client Usage
-
```
vi ~/.pypirc
```
```
[distutils]
index-servers =
    local
[local]
repository: http://{instance_public_ip}:{port_for_running_container}
username: {user_name}
password: {user_password}
```
Create `setup.py` at the root directory of your package:
```python
from setuptools import setup, find_packages

with open("README.md", "r") as fh:
    long_description = fh.read()

setup(
    name="package_name",
    version="0.0.1",
    author="Sea Jung",
    author_email="{some_email}",
    description="Package for something",
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/{some_repo}",
    packages=['some_package'],
    classifiers=[
        "Programming Language :: Python :: 3"
    ],
    install_requires=[
       'aiohttp',
    ],
    python_requires='>=3.9',
)
```

Managing Packages
-
- Uploaded packages are stored in Docker's local storage.
- Check the container ID with `docker ps`, then exec into it:
```
docker exec -it {container_id} /bin/bash
```
- Packages can be found under `/data/packages`
