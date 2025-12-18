# 2-Tier Architecture Deployment Using A Single Ansible Script:
## Project Overview:
This project demonstrates the deployment of a 2-tier application architecture using Ansible automation.

The Architecture Consists Of:

- Application Server (App Tier) – Hosts the web application and related services
- Database Server (DB Tier) – Hosts the database service
Both tiers are provisioned and configured using a single Ansible playbook, highlighting best practices in Infrastructure Automation and Configuration Management.

This project is ideal for DevOps beginners and Cloud learners who want hands-on experience with real-world automation scenarios.

##  Project Structure:
├── inventory.ini

├── 2-tire.yml

└── README.md

## Features:
- Automated setup of App Tier and DB Tier using Ansible
- Single playbook to manage multiple host groups
- Clear separation of application and database responsibilities
- Idempotent and repeatable execution
- Easy to scale and reproduce in different environments

## Prerequisites:
Ensure the following before running the playbook:

- Ansible installed on the control node

      sudo yum  install ansible -y 

- SSH access to App Server and DB Server

- Properly configured inventory.ini

## Inventory Configuration (inventory.ini):

        [appserver]
        172.31.33.181 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/jenkin.pem 
        [dbserver]
        172.31.37.255 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/jenkin.pem 

## Explanation
- Hosts are grouped into appservers and dbservers
- SSH authentication is done using a private key
- Private IPs are used for internal communication
## App Server And DB Server Configuration(2-tier.yml):

      # appserver
      ---
      - name: installation of appserver
        hosts: appserver
        become: yes
        vars:
         packages:
          - nginx
          - php
          - php-fpm
         services:
          - nginx
          - php-fpm
         web_file_path: /usr/share/nginx/html/index.php
        tasks:
        - name: install nginx, php, php-fpm
          ansible.builtin.dnf:
            name: "{{packages}}"
            state: present
        - name: start and enable nginx, php-fpm
          ansible.builtin.systemd_service:
            name: "{{item}}"
            state: started
            enabled: true
          loop: "{{services}}"
        - name: deploy php on nginx
          ansible.builtin.copy:
            dest: "{{web_file_path}}"
            content: |
             <?php
             phpinfo();
             ?>
      # dbserver
        - name: installation on dbserver
          hosts: dbserver
          become : yes
          vars: 
           db_pkg: mariadb105-server
           db_service: mariadb
           db_name: FCT
          tasks:
        - name: install mariadb
          ansible.builtin.dnf:
            name: "{{db_pkg}}"
            state: present
        - name: start and enable mariadb
          ansible.builtin.systemd_service:
            name: "{{db_service}}"
            state: started
            enabled: true
        - name: create a mysql database
          ansible.builtin.shell: |
            mysql -u root -e "CREATE DATABASE IF NOT EXISTS {{ db_name }};"

## Execution Command:
## Run the playbook using the following command:
    ansible-playbook -i inventory.ini 2-tier.yml --syntax-check

    ansible-playbook -i inventory.ini 2-tier.yml
## PHP Application Output:
Open the application in a browser:
http://<APP_SERVER_PUBLIC_IP>/index.php You should see the PHP Info page, confirming a successful deployment.

## Screenshots:
## Ansible Playbook Execution:

![](./img/Screenshot%202025-12-18%20131140.png)
## AWS EC2 Instances:

![](./img/Screenshot%202025-12-18%20131213.png)

## PHP Output:

![](./img/Screenshot%202025-12-18%20131348.png)

## Database:

![](./img/Screenshot%202025-12-18%20131111.png)

## Conclusion:
This project demonstrates a real-world 2-tier application deployment using Ansible on AWS. It showcases automation, infrastructure management, and service orchestration following DevOps best practices.

## Author:
## Name: Iresh Kanashetti