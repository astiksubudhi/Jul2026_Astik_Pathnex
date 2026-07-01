# Day 01 L2 - Basics

# Ansible Task - Install Nginx On Pathnex Server

---
- name: Install nginx on Pathnex Server
  hosts: all
  become: yes

tasks:
  - name: Install nginx
    yum:
      name: nginx
      state: present



--- 
# Docker
# Docker install & First Container Creation
docker --version
docker run ubuntu echo "Hello World from Pathnex"

# Docker File
FROM ubuntu:24.04
CMD ["echo", "Hello World from Pathnex"]