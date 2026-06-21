---
layout: post
title: "Getting Started with AWS CodeCommit"
category: done
lang: en
ref: start-aws-codecommit
---

### Create a User
- Create an IAM user with the appropriate settings and save the account credentials as a CSV file.

### Grant IAM Permissions (skip this and you'll get 403 on git operations)
- Go to Permissions > Add permissions > Attach policies directly
- Search "codecommit" and select: `AWSCodeCommitFullAccess`, `AWSCodeCommitPowerUser`

### Create a Repository in CodeCommit
- Free for up to 5 users and 50 GB. Effectively free for web deployment purposes as long as you don't do anything unusual.
- After creating the repo, click "Clone URL > Clone HTTPS"

### Clone Locally
- Assumes git is installed on your local machine.
- `git clone {HTTPS URL you copied}`
- Open the CSV file you downloaded and enter the UserName and Password when prompted.
- Clone completes successfully.

### Push an Existing Repo to AWS
If you have an existing repo elsewhere and want to push it wholesale to AWS:
```cmd
git remote add awsorigin {HTTPS URL you copied}
git push -u awsorigin main
```
