# Day 3 L2 - Ansible, Terraform & Kubernetes Basics

# Ansible - Install and Start Service

- name: Install and Start Apache
  hosts: all
  become: yes
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: present

    - name: Start Apache
      service:
        name: httpd
        state: started
        enabled: yes

# Terraform - EC2 Instance(t3.medium)

provider "aws" {
    region = "us-east-1"
}
resource "aws_instance" "PathnexEC2" {
    ami = "ami-0abcd1234abcd1234"
    instance_type = "t3.medium"
    tags = {
        Name = "Pathnex-T3"
    }
}
# kuberenetes- Create a Replicaset with 3 relicas

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: pathnex-replicaset
spec:
  replicas: 2
  selector:
   matchLabels:
     app: pathnex-app
  template:
    metadata:
      labels:
        app:pathnex-app
    spec:
      containers:
        - name: app
          image: nginx
          ports:
            - containerPort: 80


---
# Shell Script- Usr Infor

#!/bin/bash
echo "Current User: $(whoami)"
echo "Current User Group: $(groups)"


---
# Docker file for Nginx web server
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html

# HTML
<h1>Hello World from Pathnex<h1>

# Bash
# Real Path
/usr/share/nginx/html

# Bash
docker build -t pathnex-nginx .
docker run -d -p 80:80 pathnex-nginx