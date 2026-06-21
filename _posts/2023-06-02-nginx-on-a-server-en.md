---
layout: post
title: "Deploying Multiple Services (FastAPI, Streamlit) on a Single AWS EC2 with nginx"
category: done
lang: en
ref: nginx-on-a-server
---

### Background
- When you create an EC2 instance, AWS gives you one public DNS.
- I wanted to use that single DNS efficiently: set up an nginx proxy and route to both a frontend server and a backend server via URI paths.
- Currently running on one machine, but I wanted a setup that requires minimal work if we scale out or move to a container environment later.

### nginx Configuration
nginx serves two roles:
- As an HTTP server for static files (HTML, CSS, JavaScript, images)
- As a reverse proxy that forwards requests to application servers

The plan: deploy the frontend (Streamlit) on port 8501, and the backend (FastAPI) on port 8000.

```
cd /etc/nginx/sites-available
sudo vi {your-aws-hostname}.amazonaws.com
```
Enter the following config, then save with `:wq`:
```
server{
       server_name {your-aws-hostname}.amazonaws.com;
       location / {
           include proxy_params;
           proxy_pass http://127.0.0.1:8501;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
       }
       location /api {
           include proxy_params;
           proxy_pass http://127.0.0.1:8000;
       }
}
```
- The three extra lines under the frontend location are for WebSocket (ws) support — Streamlit sends requests to `ws://{hostname}/_stcore/stream`.

Create a symlink to enable the config:
```cmd
ln -s /etc/nginx/sites-available/{your-aws-hostname}.amazonaws.com /etc/nginx/sites-enabled/{your-aws-hostname}.amazonaws.com
```

Restart nginx:
```cmd
sudo service nginx restart
```

If it keeps showing the nginx default page, remove the defaults:
```cmd
sudo rm /etc/nginx/sites-available/default
sudo rm /etc/nginx/sites-enabled/default
```

### Deploying FastAPI
Using gunicorn:
```cmd
python3 -m gunicorn -k uvicorn.workers.UvicornWorker main:app --daemon --access-logfile ./gunicorn-access.log
```

### Deploying Streamlit
- Used tmux for deployment. Not sure if this is the "right" way, but it's quick and easy to spin up when someone needs a demo fast.
- Create a tmux session, attach with `tmux attach -t <session-number>`, run `streamlit run app.py`.
- Press Ctrl+b then d to detach — the server keeps running in the background.
- [Reference article](https://medium.com/@data.science.enthusiast/how-to-deploy-a-streamlit-machine-learning-app-over-aws-ec2-instance-12b6751268f1)
