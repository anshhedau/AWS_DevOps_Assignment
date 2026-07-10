# AWS DevOps Internship Assignment

## Objective
Deploy a simple website on an AWS EC2 instance using Nginx.

## Project Files
- `index.html` - Website hosted on the EC2 instance.

## AWS Services Used
- Amazon EC2
- Security Groups

## Linux Commands Used

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl restart nginx
df -h
free -h
ps aux
```

## Deployment Steps
1. Launch an Ubuntu EC2 instance.
2. Allow inbound ports 22 (SSH) and 80 (HTTP).
3. Connect using SSH.
4. Install Nginx.
5. Replace `/var/www/html/index.html` with this project's `index.html`.
6. Open the EC2 Public IP in a browser.

## Author
Ansh A. Hedau
