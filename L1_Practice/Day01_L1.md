# Day 01 L1 - Basic

# Ansible Task - Install Nginx on Pathnex Server

---
- name: Install nginx on Pathenex Server
  hosts: all
  become: yes

  tasks:
    - name: Install nginx
    yum:
      name: nginx
      state: present


---
# Terraform Task- Create EC2 Instance

provider "aws" {
    region - "us-east-1"
}

resource "aws_instance" "PathnexEC2" {
    ami = "ami-0abcd1234abcd1234"
    instance_type =  "c5.xlarge"

    tags = {
        Name = "Pathnex-EC2"
    }
}

---
# Kubernets Task - Ceate nginx pod

apiVersion: v1
kind: Pod
metadata:
  name: pathnex-pod
spec:
  containers:
    - name: web
      image: nginx:latest
      ports:
        - containerPort: 80


---
# Shell Script - Print Date & HostName

#!/bin/bash
echo "Date: $(date)"
echo "Hostname: $(hostname)"

---
# Git Integration
# Jenkins Pipeline - Checkout Git

pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main' , url: 'https://github.com/Pathnex/sample-java-app.git'
            }
        }
        stage('List Files') {
            steps {
                sh 'ls -la'
            }
        }
    }
}







---
# GitLab CI - Checkout Git

stages:
  - checkout


git-checkout:
  stage: checkout
  script:
    - git clone https://github.com/Pathnex/sample-java-app.git
    - cd sample-java-app
    - ls-la