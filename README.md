# AWS Linux Web Server Deployment Using EC2 and Nginx

## Project Overview

This project demonstrates how to deploy a static website on an AWS EC2 instance using Ubuntu Server 24.04 LTS and Nginx.

The objective was to understand cloud computing fundamentals, Linux server administration, SSH connectivity, security groups, and web server deployment through practical implementation.

## Architecture Diagram


## Architecture Diagram

```mermaid
flowchart TD
    A["Internet / Website Visitor"]
    B["AWS Security Group"]
    C["Amazon EC2 Instance"]
    D["Ubuntu Server 24.04 LTS"]
    E["Nginx Web Server"]
    F["HTML and CSS Website"]
    G["Windows PowerShell"]

    A -->|HTTP Port 80| B
    B --> C
    C --> D
    D --> E
    E --> F
    G -->|SSH Port 22| B
```

## Technologies and AWS Services Used

- **Amazon EC2:** Cloud-based virtual server.
- **Ubuntu Server 24.04 LTS:** Linux operating system.
- **Nginx:** Web server used to host the website.
- **AWS Security Groups:** Control inbound network traffic.
- **SSH:** Secure remote server connection.
- **HTML and CSS:** Used to create the webpage.
- **Windows PowerShell:** Used to connect to EC2 through SSH.

## Implementation Steps

### 1. Launch EC2 Instance
- Selected Ubuntu Server 24.04 LTS.
- Selected the t3.micro instance type.
- Configured 8 GiB of storage.
- Created an RSA key pair for SSH authentication.
- Enabled a public IPv4 address.

### 2. Configure Security Groups

Configured the following inbound rules:

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote server administration |
| HTTP | 80 | Website accessibility |

SSH access was restricted to my IP address, while HTTP access was allowed from the internet.

### 3. Connect to Ubuntu Using SSH

Connected to the EC2 instance using Windows PowerShell and the downloaded `.pem` private key.

```bash
ssh -i "linux-server-key.pem" ubuntu@YOUR_PUBLIC_IP
```

### 4. Update Ubuntu Packages

```bash
sudo apt update
```

### 5. Install Nginx

```bash
sudo apt install nginx -y
```

Started and enabled the Nginx service:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verified the service:

```bash
sudo systemctl status nginx
```

### 6. Create a Custom HTML Webpage

Created the webpage inside the Nginx default web directory:

```bash
sudo nano /var/www/html/index.html
```

Added custom HTML and CSS to create a simple welcome page.

### 7. Access the Website

Opened the EC2 Public IPv4 address in a web browser:

```text
http://YOUR_PUBLIC_IP
```

Successfully accessed the custom webpage hosted on the AWS EC2 instance.

## Key Learnings

Through this hands-on project, I learned:

- How Amazon EC2 provides on-demand computing resources.
- How to launch and configure a Linux virtual machine.
- How SSH enables secure remote server access.
- How AWS Security Groups control network traffic.
- How to install and manage software using Ubuntu commands.
- How Nginx serves static website content.
- How to deploy and access a public website using an EC2 public IP address.

## Future Enhancements

- Configure HTTPS using SSL/TLS.
- Explore Amazon S3 static website hosting.
- Integrate Amazon CloudFront for content delivery.
- Explore DNS management using Amazon Route 53.
- Improve the website with responsive HTML and CSS.

## Project Outcome

Successfully deployed and accessed a
