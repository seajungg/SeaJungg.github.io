---
layout: post
title: "Setting Up a Basic Dev Environment on AWS Linux 2 (Updating OpenSSL, Installing pyenv)"
category: done
lang: en
ref: aws-linux2
---

I tried AWS Linux 2 AMI after seeing a colleague use it, but a lot of packages are outdated.
OpenSSL 1.0.2 is the default, but the openai package requires 1.1.1+:
```
ImportError: urllib3 v2.0 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'OpenSSL 1.0.2k-fips  26 Jan 2017'.
```
I'll need to fold these commands into a patch manager or build a custom AMI at some point.

Update OpenSSL:
```cmd
wget https://www.openssl.org/source/openssl-1.1.1u.tar.gz
tar xzvf openssl-1.1.1u.tar.gz
cd openssl-1.1.1u
./config
make
sudo make install

openssl version -a
```

Install pyenv for proper Python version management:
```
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
```

You also need development tools installed before pyenv can build Python:
```
sudo yum groupinstall -y "Development Tools"
```

Only then will the following work:
```
pyenv install 3.10.12
```
