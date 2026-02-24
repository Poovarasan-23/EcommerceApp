# EcommerceApp
Project Summary
This project demonstrates an end-to-end CI/CD pipeline for deploying a React application using modern DevOps tools and cloud infrastructure.
The application source code is hosted on GitHub, and a Jenkins pipeline is configured to automatically:
1.	Checkout the source code
2.	Build the React application
3.	Create a Docker image
4.	Push the image to Docker Hub
5.	Deploy the container on an AWS EC2 instance
The React application is containerized using Docker and served via Nginx inside the container. The Docker image is stored in Docker Hub under the repository:
poov23/react-app
The application is deployed on an AWS EC2 (Amazon Linux) instance and made accessible via the public IP address.
For monitoring, Prometheus is used to track the health status of the running application container. The monitoring setup ensures visibility into application uptime and supports alerting if the service goes down.
Tools & Technologies Used
•	GitHub (Source Code Management)
•	Jenkins (CI/CD Automation)
•	Docker (Containerization)
•	Docker Hub (Image Registry)
•	AWS EC2 (Cloud Hosting)
•	Nginx (Web Server)
•	Prometheus (Monitoring)
Outcome
•	Automated build and deployment pipeline
•	Containerized React application
•	Cloud-based deployment
•	Basic health monitoring using Prometheus
•	Production-style DevOps workflow implementation

App Deployed URL: http:// 52.66.212.82:80
