# Day 04- L2- Basic CI/CD Concepts with Jenkins & GitLab

# Jenkinsfile - Basic CI Pipeline

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building Prokect'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Tests'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}

---
# Gitlab CI/CD - Basic Pipline

stages: 
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - echo "Building Project"

test:
  stage: test
  script: 
    - echo "Running Test"

deploy:
  stage: deploy
  script:
    - echo "Deploying Application"

---
# Asnisble- Install and Configure Nginx
- name: Install and Configure Nginx
  hosts:all
  become: yes
  tasks:
    - name: install nginx
      yum:
        name: nginx
        state: present
    - name: configure nginx
      template:
        src: nginx.conf.j2
        dest: /ect/nginx/nginx.conf
    - name: start nginx service
      service: 
        name: nginx
        state: started
        enabled: yes

---
 # Terraform - EC2 with Security Group

 resource "aws_security_group" "example" {
    name = "example_security-group"
    description = "Allow SSH and HTTP"
    ingress {
        from_port = 22
        to_port = 22
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
    }

    ingress {
        from_port = 80
        to_port = 80
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
    }

    egress {
        from_port = 0
        to_port = 0
        protocol = "-1"
        cidr_blocks = ["0.0.0.0/0"]
    }
 }

---
# Docker
# Apache Container

FROM ubuntu:24.04
RUN apt updat & apt install apache2 -y
RUN echo "Hello Pathnex" > /var/www/html/index.html
CMD ["apachectl", "-D", "FOREGROUND"]

---
 # Bash Real Path

/var/www/html