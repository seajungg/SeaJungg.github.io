---
layout: post
title: "Adding an HTTPS Certificate to an Existing ingress-nginx Setup"
category: done
lang: en
ref: http-to-https
---

Summary
-
- External DNS must already be installed.
- Create a certificate in AWS Certificate Manager.
- Reference: https://kubernetes.github.io/ingress-nginx/deploy/#aws
- Download `deploy.yaml`, replace `VPC CIDR` and the `SSL/TLS certificate ARN`, then apply with `k apply -f`.
- After that, any Ingress you register will automatically get HTTPS and HTTP→HTTPS redirect.

What We're Trying to Do
-
- When using Ingress + Ingress Controller, SSL/TLS should be configured at the Ingress Controller level.
- The current EKS setup uses ingress-nginx + External DNS.

Creating the Certificate
-
- Issue an SSL/TLS certificate for your DNS in Route 53.
- In AWS Certificate Manager, click "Request Certificate".
- Register as `*.{domain}.com` to cover all subdomains, choose DNS validation, and complete the request.
- CNAME validation via DNS → certificate is issued immediately.

Adding an Ingress
- Add an Ingress → External DNS adds a CNAME → ingress-nginx attaches the cert and handles redirects automatically.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: alb
    nginx.ingress.kubernetes.io/cors-allow-methods: PUT, POST, GET, OPTIONS
    nginx.ingress.kubernetes.io/cors-allow-origin: http://*.whatever.com
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
  name: ingress-nginx
  namespace: whatever
spec:
  ingressClassName: nginx
  rules:
  - host: whatever-dev.whatever.com
    http:
      paths:
      - backend:
          service:
            name: whatever-whatever-app-service
            port:
              number: 8080
        path: /
        pathType: Prefix
```

What follows is a record of all the wrong turns I took — you probably don't need to read it, but future-me might be bored enough to look.
-
- HTTPS worked but HTTP didn't. While fiddling with the config I got stuck in a "too many redirects" loop related to TLS termination.
- The culprit was a conflict between `force-ssl-redirect: "true"` and `ssl-passthrough: "true"`.
- There was also a port naming mismatch: the deployment said "send here" but the container hadn't defined that port, causing "no response".

The actual fix: download the official deploy.yaml and apply it cleanly:
```
wget https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/aws/nlb-with-tls-termination/deploy.yaml
```
Replace the CIDR and ACM ARN values with your actual values, then `k apply -f deploy.yaml`.

Manual edits needed (if not using the yaml approach):

**(1) ingress-nginx-controller Service**
`k edit service ingress-nginx-controller` — add these 6 annotations:
```
service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
service.beta.kubernetes.io/aws-load-balancer-connection-idle-timeout: "60"
service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
service.beta.kubernetes.io/aws-load-balancer-ssl-cert: arn:aws:acm:XXXXXXXX
service.beta.kubernetes.io/aws-load-balancer-ssl-ports: https
service.beta.kubernetes.io/aws-load-balancer-type: nlb
```
And update the ports spec:
```
spec:
  ports:
  - appProtocol: http
    name: http
    nodePort: 30519
    port: 80
    protocol: TCP
    targetPort: tohttps
  - appProtocol: https
    name: https
    nodePort: 30907
    port: 443
    protocol: TCP
    targetPort: http  # missing this causes 400 "HTTP request was sent to HTTPS port"
```

**(2) Deployment**
`k edit deployment ingress-nginx-controller` — add the `tohttps` port:
```
ports:
- containerPort: 80
  name: http
  protocol: TCP
- containerPort: 80
  name: https
  protocol: TCP
- containerPort: 2443
  name: tohttps
  protocol: TCP
- containerPort: 8443
  name: webhook
  protocol: TCP
```

**(3) ConfigMap**
`k edit configmap ingress-nginx-controller`:
```
allow-snippet-annotations: "true"
http-snippet: |
  server {
    listen 2443;
    return 308 https://$host$request_uri;
  }
proxy-real-ip-cidr: 10.XXXXX  # your VPC CIDR
use-forwarded-headers: "true"
```

Conclusion
-
- Don't try to hand-apply what's already in a Helm chart. Just use the official deploy.yaml.
