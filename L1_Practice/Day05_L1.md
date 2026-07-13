# Day 05 - L1- handlers, User-Data, Resource Limits

# Ansible- Handler to Restart Nginx

--- 
- name: Manage Nginx
  hosts: all
  become: yes

tasks:
  - name: Update Config File
    copy:
      src: index.html
      dest: /usr/share/nginx/html/index.html
    notify: Restart Nginx

handlers:
  - name: Restart Nginx
    service:
      name: nginx
      state: restarted

---
# Terraform - EC2 with User Data (c6a.12xlarge)

resource "aws_instance" "PathnexEC2" {
    ami = "ami-0abcd1234abcd1234"
    instance_type = "c6a.12xlarge"

    user_date = <<EOF
#!/bin/bash
yum install -y httpd
systemctl start httpd
EOF
    tags = {
        Name = "Pathnex-EC2"
    }    

}

---
# Kubernetes - Resource Limits

apiVersion: v1
kind: Pod
metadate:
  name: Pathnex-Limited-Pod
spec: 
  containers:
    - name: app
      image: nginx
      resouces:
        limits:
          memory: "256Mi"
          cpu: "500m"

---
# Environmental Variables
## Jenkins Pipeline - User Envirnment Variables

pipeline {
    agent any
    environment {
        INSTITUTE_NAME = "Pathnex"
    }

    stages {
        stage('Print') {
            steps {
                sh 'echo "Welcome to $INSTITUTE_NAME Devops Training"'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package -D institute.name=$INSTITUTE_NAME'
            }
        }
    }
}

# Gitlab CI - use Environment Variable

stages:
  - build

variables:
  INSTITUTE_NAME: "Pathnex"

build:
  stage: build
  image: maven:3.8.1-jdk-17
  script: 
    - git clone https://github.com/Pathnex/sample-java-app.git
    - cd sample-java-app
    - echo "Welcome to $INSTITUTE_NAME DevOps Training"
    - mvn clean package -Dinstitute.name=$INSTITUTE_NAME

