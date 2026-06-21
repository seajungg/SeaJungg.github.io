---
layout: post
title: "Adding a New EKS Cluster to an Existing Private Subnet"
category: done
lang: en
ref: new-cluster-on-same-private-subnet
---

- EKS clusters discover the subnets they can use based on tags.
- When adding a new cluster to existing private subnets, all of those subnets need to be tagged.
- Go into each designated private subnet and add the tag: `kubernetes.io/cluster/cluster-name`
- Reference: https://repost.aws/ko/knowledge-center/eks-vpc-subnet-discovery
