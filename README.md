## Deploying a Static Website on AWS EC2 (Ubuntu + Nginx)

This project demonstrates how to launch an **AWS EC2 instance**, configure a **Linux server (Ubuntu)**, and deploy a simple static website using **Nginx**.  
It’s a beginner-friendly project to get hands-on with **AWS cloud computing**.

---

## Project Requirements
- AWS Account
- AWS Free Tier eligible
- Linux system with terminal access
- SSH client (built-in on Linux/Mac, use PuTTY on Windows if needed)
- Visual Studio Code (optional, but recommended)

---

## Step 1: Create an AWS Account
1. Go to [AWS](https://aws.amazon.com/) and create an account.  
2. Add payment method (you will stay in Free Tier if you use `t2.micro`).  
3. Log in to the **AWS Management Console**.

---

## Step 2: Launch an EC2 Instance
1. In AWS Console, search for **EC2** and click **Launch Instance**.  
2. Configure instance:
   - **Name**: `MyStaticSite`
   - **AMI**: Ubuntu Server 22.04 LTS (Free Tier)
   - **Instance Type**: `t2.micro` (Free Tier)
   - **Key Pair**: Create new → download `.pem` file
   - **Network Settings**:
     - VPC: default
     - Subnet: default
     - Auto-assign Public IP: Enabled
     - Security Group: add rules
       - **SSH (22)** → My IP
       - **HTTP (80)** → 0.0.0.0/0, ::/0
3. Click **Launch Instance** and wait for it to start.  

---

## Step 3: Connect to EC2
1. Open terminal and go to folder where `.pem` file is stored.  
2. Secure your key file:
   ```bash
   chmod 400 MyStaticSite.pem
   ```
  Connect to your instance (replace IP with your instance’s public IP):
```bash
ssh -i MyStaticSite.pem ubuntu@<public-ip>
```
## Step 4: Update and Install Nginx

Inside the EC2 terminal:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
```

Start and enable nginx:
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check status:
```bash
systemctl status nginx
```

At this point, visiting http://<public-ip> in your browser should show the Nginx Welcome Page.

## Step 5: Deploy Static Website

Create/edit the HTML file:
```bash
sudo nano /var/www/html/index.html
```

Add simple HTML:
```bash
<!DOCTYPE html>
<html>
<head>
    <title>My Static Website</title>
</head>
<body>
    <h1>Hello from AWS EC2 + Nginx 🚀</h1>
    <p>This is my first static website on AWS!</p>
</body>
</html>
```

Save (CTRL+O, Enter) and exit (CTRL+X).

Refresh your browser → your page should now be live 

## Step 6: Verify Connectivity

From your local machine:
```bash
ping <public-ip>
```

From inside EC2:
```bash
curl localhost
```

## Step 7: Firewall (if needed)

Check Ubuntu firewall:
```bash
sudo ufw status
```

If active, allow Nginx:
```bash
sudo ufw allow 'Nginx Full'
sudo ufw reload
```

## Learning Outcomes

By completing this project, you will:

Understand AWS EC2 instances and networking
Connect to remote Linux servers via SSH
Install and configure Nginx web server
Deploy and host static websites on AWS
Gain exposure to security groups and firewall rules
Learn basics of domain and SSL setup
Be ready to host and deploy future projects

## Tools & Technologies

AWS EC2 (Ubuntu Server 22.04 LTS)
Nginx Web Server
SSH (OpenSSH Client)
Visual Studio Code (optional, with Remote-SSH or AWS Toolkit extension)

## Final Result

You should see your static website served directly from AWS EC2 

https://roadmap.sh/projects/ec2-instance
