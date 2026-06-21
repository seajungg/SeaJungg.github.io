---
layout: post
title: "Making an EKS Ingress Controller in a Private Subnet Create a Load Balancer in a Public Subnet"
category: done
lang: en
ref: public-deploy-at-private-subnet
---

When deploying ingress-nginx, remove this line from the Service:
```
service.beta.kubernetes.io/aws-load-balancer-internal: "true"
```

Then, add the following tag to a public subnet in the same VPC as the cluster's private subnet:
```
key   = "kubernetes.io/cluster/${local.cluster_name}"
value = "shared"
```

If the subnet hasn't been used with EKS before, also add:
```
key   = "kubernetes.io/role/elb"
value = "1"
```
