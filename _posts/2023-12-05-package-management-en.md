---
layout: post
title: "Managing Python Packages with Poetry and Sharing the Environment with a Teammate"
category: done
lang: en
ref: package-management
---

Goal
-
- Help a new teammate get the project running locally.
- Looked into how teams share dev environments — the consensus seems to be "the architect just decides the setup."
- So I'll do that.

Remove Unused Packages
-
- When experimenting during development, packages often get added to `pyproject.toml` without being intentionally kept. Clean those out.

Pin Python and Poetry Versions in the README
-
- Everyone needs the same development environment regardless of platform.
- Different python or poetry versions will produce different resolved package versions.
- This setup uses python==3.10.* and poetry==1.5.1.

Understand What the Recipient Needs to Do
-
- If they only need to run the project: export with `poetry export -f requirements.txt --output requirements.txt --without-hashes` and have them install from that.
- If they'll be modifying code: guide them to use poetry directly.

Match Python Version with pyenv
-
- Poetry only pins down to the major version.
- Some packages may pin to the patch version as well, so double-check.

Useful Poetry Commands
-
- `poetry show --tree` — shows the full dependency tree. Save with `> tree.txt` and search through it.
- `poetry show {package_name}` — shows the version, description, and which packages depend on it.

Test in a Fresh Environment
-
```bash
# Create directory and deactivate any active virtual env
mkdir test_python_ver
cd test_python_ver
deactivate

# Install the specific patch version to verify compatibility
pyenv install 3.10.12
pyenv local 3.10.12

# Confirm the Python version
pyenv version
python --version
python3 --version

# Create and activate a virtual environment
python -m venv testvenv
source testvenv/bin/activate

# Install the pinned poetry version
pip install poetry==1.5.1

# Verify it installed into the venv
testvenv/bin/python -m poetry --version

# Clone the repo and check out the dev branch
git clone {repo_url}
cd {repo_dir}
git checkout dev

# Install packages with poetry
poetry env use 3.10
poetry install

# Inject required env vars and run
export SOME_KEY=value
poetry run start
```
