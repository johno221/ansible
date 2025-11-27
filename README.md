# Ansible Automation Toolkit

This repository contains a collection of Ansible playbooks and roles
used for system provisioning, user management, directory setup,
variable handling and automation of common administration tasks.

It is intended as a practical DevOps / Infrastructure as Code showcase.

## requirement

# create testing envs
sudo snap install multipass 

multipass launch --name node1 --mem 1G --disk 10G
multipass launch --name node2 --mem 1G --disk 10G
multipass launch --name node3 --mem 1G --disk 10G
multipass launch --name node4 --mem 1G --disk 10G

multipass list 
multipass shell node1 

# keep open ssh to provides secure remote access
sudo apt install openssh-server

sudo apt update
sudo apt install ansible -y
sudo apt install openssh-server python3 -y
sudo apt install virtualbox-qt 

# docu 
ansible-doc -l | grep service

## userfull script 
ansible all -m apt -a update_cache=true --become --ask-become-pass

# install vim imperativ
ansible all -m apt -a name=vim --become 
ansible all -m apt -a "name=snapd state=latest" --become