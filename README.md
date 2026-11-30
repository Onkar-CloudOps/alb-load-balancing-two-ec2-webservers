<div align="center">

# ⚖️ Load Balancing Two EC2 Web Servers with AWS ALB

### 🚀 Apache2 on two EC2 instances + Target Group + Application Load Balancer

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![ALB](https://img.shields.io/badge/Load_Balancer-ALB-8C4FFF?style=for-the-badge&logo=amazonaws&logoColor=white)
![Apache](https://img.shields.io/badge/Apache2-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Region](https://img.shields.io/badge/Region-us--east--2_Ohio-2ea44f?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=for-the-badge)

</div>

---

## 📌 Overview

This project deploys a static HTML page on **two EC2 web servers** (connected with **PuTTY**), adds both to a **Target Group**, and puts an **Application Load Balancer (ALB)** in front of them.

It demonstrates:

1. 🖥️ Hitting each web server **directly using its public IP**
2. 🌐 Hitting the **ALB DNS name**, which serves traffic from either server

---

## 🏗️ Architecture

```mermaid
flowchart TD
    U([🌍 User / Browser]) --> ALB[⚖️ Application Load Balancer<br/>WebServer-LB1]
    ALB --> TG[🎯 Target Group<br/>WebServer-TG1 · HTTP:80]
    TG --> W1[🟦 WebServer1<br/>Apache2 · 18.191.88.193]
    TG --> W2[🟩 WebServer2<br/>Apache2 · 18.217.16.7]

    style U fill:#ffe0b2,stroke:#fb8c00,color:#000
    style ALB fill:#e1bee7,stroke:#8e24aa,color:#000
    style TG fill:#bbdefb,stroke:#1e88e5,color:#000
    style W1 fill:#b3e5fc,stroke:#0288d1,color:#000
    style W2 fill:#c8e6c9,stroke:#43a047,color:#000
```

---

## 🧰 Environment

| 🔧 Component | 📋 Value |
|---|---|
| ☁️ Cloud / Region | AWS, US East (Ohio) `us-east-2` |
| 🖥️ EC2 instances | `WebServer1`, `WebServer2` (t3.micro) |
| 🐧 OS / Web server | Ubuntu + Apache2 |
| ⚖️ Load balancer | `WebServer-LB1` (Application, Internet-facing, IPv4) |
| 🎯 Target group | `WebServer-TG1` (HTTP:80, target type Instance) |
| 🔐 Security group | `Linux-SG` (SSH 22, HTTP 80) |
| 🔌 SSH client | PuTTY |
| 🗂️ Source control | Git + GitHub |

| 🖥️ Server | 🌐 Public IPv4 | 🔒 Private IPv4 |
|---|---|---|
| 🟦 WebServer1 | `18.191.88.193` | - |
| 🟩 WebServer2 | `18.217.16.7` | `172.31.20.62` |

---

## 🪜 Step 1: Launch the EC2 instances

1. Launch two `t3.micro` instances named **WebServer1** and **WebServer2**.
2. Attach the security group `Linux-SG`.
3. Wait until both show **Running** and **3/3 checks passed**.

<p align="center"> <img src="https://github.com/user-attachments/assets/88014741-2e2f-44ac-9f49-89ff4ea3ac09" alt="EC2 Instances" width="850" height="650"> </p>

---

## 🔐 Step 2: Configure the Security Group

`Linux-SG` inbound rules:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| 🔑 SSH | TCP | 22 | 0.0.0.0/0 | PuTTY access |
| 🌐 HTTP | TCP | 80 | 0.0.0.0/0 | Web traffic (direct and via ALB) |

> [!WARNING]
> `0.0.0.0/0` on SSH is fine for a lab, but restrict it to your own IP in any real environment.

<p align="center"> <img src="https://github.com/user-attachments/assets/4452fe21-844c-4bb4-bef4-7f2401e96de0" alt="Security Group" width="850" height="650"> </p>

---

## 💻 Step 3: Connect with PuTTY and install Apache

Connect to each server with PuTTY, then run:

```bash
sudo su -
apt update -y
apt install apache2 -y
systemctl start apache2
systemctl enable apache2
vim /var/www/html/index.html
```

Example page content (use `My Web Server 1` on server 1 and `My Web Server 2` on server 2):

```html
<h1 style="text-align:center; margin-top:20%;">My Web Server 1</h1>
```

---

## 🗂️ Step 4: Push the code to GitHub

```bash
apt install git -y
cd /var/www/html/
git init
git add index.html
git commit -m "Index.html file for Web Server 1"
git remote add origin https://github.com/Onkar-CloudOps/alb-load-balancing-two-ec2-webservers.git
git branch -M main
git push -u origin main
```

If Git reports unrelated histories (both servers push to the same repo):

```bash
git config pull.rebase false
git pull origin main --allow-unrelated-histories
git add .
git commit -m "Merge remote changes"
git push -u origin main
```

> [!TIP]
> Both servers write `index.html`, so one can overwrite the other. Use different filenames (for example `index1.html` and `index2.html`) or separate branches or folders.

### 🟦 Command history on WebServer1

<p align="center"> <img src="https://github.com/user-attachments/assets/05d3d2e7-4853-4835-9808-42347a0dd085" alt="WebServer1 history" width="850" height="650"> </p>

### 🟩 Command history on WebServer2

<p align="center"> <img src="https://github.com/user-attachments/assets/e7fa3d6e-7c87-41a5-8c63-78b4faf97a36" alt="WebServer2 history" width="850" height="650"> </p>

---

## 🖥️ Step 5: Verify each server using its Public IP

### 🟦 WebServer1: `http://18.191.88.193`

<p align="center"> <img src="https://github.com/user-attachments/assets/430a0345-1aa5-4d8f-ad4a-c314400cbffb" alt="WebServer1 public IP" width="850" height="650"> </p>

### 🟩 WebServer2: `http://18.217.16.7`

<p align="center"> <img src="https://github.com/user-attachments/assets/b4418500-8bd4-4122-8a98-e8c2d94248a1" alt="WebServer2 public IP" width="850" height="650"> </p>

---

## 🎯 Step 6: Create the Target Group

1. EC2 > **Target Groups** > **Create target group**
2. Target type **Instances**, Protocol **HTTP**, Port **80**
3. Name it `WebServer-TG1`
4. Register **WebServer1** and **WebServer2** as targets

<p align="center"> <img src="https://github.com/user-attachments/assets/cf60dc81-5b82-495f-b700-8cac41da12f2" alt="Target Group" width="850" height="650"> </p>

---

## ⚖️ Step 7: Create the Application Load Balancer

1. EC2 > **Load Balancers** > **Create load balancer** > **Application Load Balancer**
2. Name `WebServer-LB1`, Scheme **Internet-facing**, IP type **IPv4**
3. Select the VPC and **3 Availability Zones** (us-east-2a, 2b, 2c)
4. Security group `Linux-SG`
5. Listener **HTTP : 80** forwarding to `WebServer-TG1`
6. Wait until the status is **Active** ✅

<p align="center"> <img src="https://github.com/user-attachments/assets/d74783b9-f6e4-4115-9436-ebb3f3dc2eb3" alt="Load Balancer" width="850" height="650"> </p>

---

## 🌐 Step 8: Verify using the ALB DNS name

```
http://webserver-lb1-559328802.us-east-2.elb.amazonaws.com
```

The ALB forwards each request to a healthy target, so the page shows **either** server.

### 🟦 Response served from Web Server 1

<p align="center"> <img src="https://github.com/user-attachments/assets/9edc6d39-183d-4121-8baa-09b8bbc2fa82" alt="ALB to WebServer1" width="850" height="650"> </p>

### 🟩 Response served from Web Server 2

<p align="center"> <img src="https://github.com/user-attachments/assets/5324ce01-62b6-42c2-baa9-95c298ec96dc" alt="ALB to WebServer2" width="850" height="650"> </p>

> [!NOTE]
> Refresh the page, or use a new tab or incognito window, to see the ALB switch between the two servers.

---

## ✅ Result

| 🔗 Request | 📄 Response |
|---|---|
| `http://18.191.88.193` (WebServer1 IP) | 🟦 My Web Server 1 |
| `http://18.217.16.7` (WebServer2 IP) | 🟩 My Web Server 2 |
| `http://webserver-lb1-559328802.us-east-2.elb.amazonaws.com` | 🟦 Web Server 1 **or** 🟩 Web Server 2 |

---

## 🛠️ Troubleshooting

- 🔴 **Targets Unhealthy or "Access issue detected":** check `systemctl status apache2`, that the page exists in `/var/www/html`, and that the security group allows HTTP 80.
- 🔴 **ALB DNS not loading:** wait for the status to become **Active** and confirm the listener forwards to `WebServer-TG1`.
- 🟡 **Always the same server:** browsers reuse connections. Try incognito, another browser, or `curl` in a loop.
- 🟡 **Git push rejected:** pull first with `--allow-unrelated-histories`.

## 🧹 Clean up (avoid charges)

1. Delete the load balancer `WebServer-LB1`
2. Delete the target group `WebServer-TG1`
3. Terminate `WebServer1` and `WebServer2`
4. Delete `Linux-SG` if no longer needed

---

<div align="center">

### 👨‍💻 Author: **Onkar**

[![GitHub](https://img.shields.io/badge/GitHub-Onkar--CloudOps-181717?style=for-the-badge&logo=github)](https://github.com/Onkar-CloudOps)

⭐ If this helped you, give the repo a star!

</div>
