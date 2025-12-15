# Lamp-Ansible-Project
# Introduction

This project demonstrates fully automated deployment of a LAMP stack (Linux, Apache, MariaDB, PHP) on Amazon Linux using Ansible. The stack includes Apache (httpd), MariaDB, and PHP (php-fpm) with a custom pink-themed PHP status page deployed automatically.

The goal of this project is to showcase hands-on DevOps automation skills and best practices for server provisioning.

## Architecture

### Flow:

- User accesses the application via browser

- Apache (httpd) handles HTTP requests

- PHP processes dynamic content

- MariaDB manages and stores application data

![](./Img/architecture.jfif)

## Project Structure

     lamp-ansible/
     │── lamp.yml
     │── README.md
     │── images/


## Technologies Used

- Ansible – Configuration management & automation

- Amazon Linux – Target operating system

- Apache (httpd) – Web server

- MariaDB – Database server

- PHP & PHP-FPM – Backend scripting

- AWS EC2 – Cloud compute

## EC2 Instance
![](./Img/instance.png)

## Ansible Playbook Highlights

- Installs required LAMP packages

- Starts and enables services automatically

- Deploys a custom pink-themed PHP status page

- Ensures idempotent and repeatable execution

## How to Run the Project
### 1. Clone the repository
    git clone <your-repo-url>

### 2. Run the Ansible playbook
      ansible-playbool lamp.yml

![](./Img/run%20command.png)

### 3. Access the application in browser
         http://<EC2-PUBLIC-IP>/

## Project Output
- Apache (httpd) running

- MariaDB service status

- PHP version

- Server hostname

- Server IP address

- Date & time

![](./Img/Output.png)

## Conclusion

This project successfully demonstrates the end-to-end automation of a LAMP stack on Amazon Linux using Ansible. By leveraging configuration management, the setup ensures consistency, repeatability, and reliability across deployments.

Through this implementation, core DevOps practices such as infrastructure automation, service orchestration, and application deployment are showcased. The custom pink-themed PHP status page provides a clear validation of Apache, PHP, and MariaDB services running together.

## Author
Pooja Jadhav

Aspiring Cloud & DevOps Engineer