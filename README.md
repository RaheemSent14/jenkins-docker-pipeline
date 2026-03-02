# 🚀 Automated CI/CD Pipeline with Jenkins & Docker

## 📌 Project Overview
This project demonstrates a fully automated Continuous Integration and Continuous Deployment (CI/CD) pipeline. Built using Jenkins, it automatically pulls code from GitHub, builds a Docker image, and deploys it to a server. 

The goal of this project was to transition from manual deployments to a streamlined, infrastructure-as-code approach, ensuring reliable and repeatable releases.

## 🛠️ Tech Stack
* **CI/CD:** Jenkins, GitHub Webhooks
* **Containerization:** Docker, Dockerhub
* **Source Control:** Git & GitHub
* **Environment:** Linux (Ubuntu)

## ⚙️ Pipeline Architecture (How It Works)
1. **Source Stage:** Developer pushes code to the GitHub repository.
2. **Trigger:** A GitHub Webhook instantly notifies the Jenkins server.
3. **Build Stage:** Jenkins clones the repository and builds a new Docker container image.
4. **Deploy Stage:** Jenkins safely deploys the containerized application, ensuring no port conflicts (handling Nginx/Apache collisions) and verifying container health.

## 🧠 Challenges & Learnings
* **Port Binding Conflicts:** Encountered issues where existing processes occupied required deployment ports. Solved by implementing dynamic port mapping and environment cleanup scripts in the Jenkinsfile.
* **Efficient Debugging:** Mastered the art of reading Jenkins build logs from the *bottom up* to quickly identify the root cause of pipeline failures, reducing debugging time significantly.
* **Staged Development:** Learned to write and test the Jenkinsfile one stage at a time (Clone -> Build -> Deploy) rather than writing the entire script at once, ensuring high-quality, bug-free automation.

## 🚀 How to Run Locally
*(We can leave this blank for now, or add a simple command like `docker-compose up` later)*
