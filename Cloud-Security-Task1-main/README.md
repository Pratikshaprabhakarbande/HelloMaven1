🔐 Cloud Security Project – Task 1

Securing an AWS EC2 Instance



📌 Project Overview

This project demonstrates how to secure a cloud server by applying basic cloud security best practices using Amazon Web Services (AWS).
The objective was to create a secure EC2 instance, restrict unauthorized access, and enable firewall protection.



🎯 Project Objectives

- Launch a secure EC2 instance on AWS
- Configure security group rules to control access
- Restrict SSH access to a specific IP address
- Install and enable firewall protection
- Apply basic cloud security hardening techniques



🛠️ Tools and Technologies Used

- Amazon Web Services (AWS) – EC2
- Ubuntu Linux
- Security Groups
- UFW Firewall
- SSH (Secure Shell)



⚙️ Implementation Steps

Step 1: Launch EC2 Instance

- Created an EC2 instance using Ubuntu AMI
- Selected t3.micro instance type
- Generated a key pair for secure login

Step 2: Configure Security Group

- Allowed SSH access only from My IP
- Enabled HTTP and HTTPS traffic
- Restricted unauthorized access

Step 3: Connect to the Instance

- Connected to the server using SSH
- Verified successful login

Step 4: Enable Firewall Protection

Executed the following commands:

sudo apt update
sudo apt upgrade -y
sudo apt install ufw -y
sudo ufw enable
sudo ufw allow 22



🔐 Security Measures Implemented

- Restricted SSH access to a trusted IP address
- Enabled firewall protection using UFW
- Applied least privilege access principle
- Secured network communication



📊 Project Outcome

Successfully deployed and secured an AWS EC2 instance by implementing firewall protection and controlled network access.
This project demonstrates practical knowledge of cloud security fundamentals.



📷 Project Screenshots

Screenshots of the implementation process are included in this repository.



🚀 Skills Demonstrated

- Cloud Security
- AWS EC2 Management
- Network Security Configuration
- Linux System Administration
- Firewall Configuration
- Access Control



👩‍💻 Author

Name: Pratiksha Bande
Domain: Cloud Security / Cybersecurity
Project: Cloud Security Beginner Lab

