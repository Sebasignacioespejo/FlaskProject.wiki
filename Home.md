# SS.TV - DevOps Infrastructure and Automation

## Overview

**FlaskProject** is a Python-based web application built using the **Flask** framework. It serves as a platform for displaying player statistics for **CS:GO**. The project leverages several modern DevOps tools and cloud technologies to automate the infrastructure deployment and management, ensuring scalability and maintainability. This repository provides the code for the application, as well as automation scripts for setting up and deploying the infrastructure.

## Technologies Used

### 1. **AWS EC2 (Elastic Compute Cloud)**

EC2 is a virtual machine used to host the Flask application. It allows for scalable deployment, enabling the app to handle a growing user base with ease. The EC2 instance is automatically provisioned using **Terraform**, ensuring consistency and reproducibility across deployments.

- **Purpose**: Hosts the Flask application.
- **Provisioning**: Automated via **Terraform**.

### 2. **AWS RDS (Relational Database Service)**

**RDS** is used for managing the PostgreSQL database, which stores player statistics. AWS handles the operational tasks such as backups, patch management, and scaling. The database is configured to interact securely with the EC2 instance.

- **Purpose**: Manages the PostgreSQL database.
- **Provisioning**: Configured and provisioned through **Terraform**.

### 3. **Docker**

Docker is used to containerize the Flask application. By creating Docker images, we ensure the app runs consistently across different environments. Docker simplifies the process of deploying the app by isolating it from the underlying infrastructure, which is essential for maintaining environment consistency in development and production.

- **Purpose**: Containerizes the Flask application.
- **Usage**: The app is run in a Docker container on EC2 instances.

### 4. **Terraform**

**Terraform** is used for Infrastructure as Code (IaC). It automates the creation and management of AWS resources, including EC2 instances, RDS databases, and security groups. This allows for consistent and repeatable deployments, reducing human error and simplifying infrastructure scaling.

- **Purpose**: Automates cloud resource provisioning.
- **Key Resources Managed**: EC2, RDS, VPC, Subnets, Security Groups.

### 5. **Ansible**

**Ansible** is employed for configuration management and deployment automation. It manages the setup of Docker on EC2, the deployment of the Flask application container, and execution of database migrations. Ansible ensures that EC2 instances are configured correctly, with necessary dependencies installed and containers deployed seamlessly.

- **Purpose**: Automates EC2 configuration, Docker installation, and app deployment.
- **Features**: 
  - Installs Docker
  - Deploys Flask app in Docker containers
  - Runs Flask database migrations

### 6. **Jenkins**

**Jenkins** is used for Continuous Integration and Continuous Deployment (CI/CD). Jenkins automates the entire software delivery pipeline, from code testing and building Docker images to pushing them to Docker Hub and deploying them to EC2 instances. It integrates with GitHub to trigger the pipeline on every code change.

- **Purpose**: Automates the testing, building, and deployment processes.
- **Key Features**: 
  - CI/CD pipeline automation
  - Integrates with GitHub for source control
  - Pushes Docker images to Docker Hub

## Workflow

### 1. **Infrastructure Provisioning (Terraform)**

- **EC2 Instances**: The EC2 instances are provisioned with the necessary configuration and security settings using Terraform. These instances serve as the host for the Flask application.
- **RDS Database**: PostgreSQL is deployed in AWS RDS to store player statistics, with secure connections established between EC2 and RDS.
- **Networking**: Security groups and networking configurations ensure the secure communication between EC2, RDS, and other components.

### 2. **Application Deployment (Docker + Ansible)**

- **Docker**: The Flask app is containerized using Docker, providing isolation and consistent execution across different environments.
- **Ansible**: Ansible automates the installation of Docker on the EC2 instance, pulls the Docker image from Docker Hub, and runs the container with the correct environment variables. It also handles Flask database migrations inside the container to ensure the app’s database is up to date.

### 3. **CI/CD Pipeline (Jenkins)**

- **Code Changes**: Jenkins automatically triggers builds and deployment when code changes are pushed to GitHub.
- **Docker Image Build**: Jenkins builds the Docker image from the repository and pushes it to Docker Hub.
- **Deployment**: Once the Docker image is pushed to Docker Hub, Jenkins deploys it to the EC2 instance, ensuring the latest version of the Flask app is always live.

## Future Improvements

- **Database Scaling**: Implement automatic scaling for the RDS database to handle large amounts of player data.
- **Monitoring**: Set up monitoring and logging (using tools like AWS CloudWatch or ELK Stack) to keep track of app performance and identify potential issues.
- **Load Balancing**: Introduce a load balancer (e.g., AWS ELB) to distribute traffic across multiple EC2 instances, improving the application’s availability and performance.

## Conclusion

The **SS.TV** demonstrates how modern **DevOps** practices can be integrated with cloud infrastructure and containerization technologies to create a robust, scalable, and maintainable web application. By leveraging **AWS EC2**, **RDS**, **Docker**, **Terraform**, **Ansible**, and **Jenkins**, the project automates both infrastructure provisioning and application deployment, ensuring continuous delivery and efficient management.
