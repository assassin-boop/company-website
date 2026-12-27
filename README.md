
# Automated CI/CD Pipeline Using Jenkins with Two Agents

## Project Overview

This project demonstrates the implementation of an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, Docker, GitHub, and AWS EC2.

The pipeline automates the process of fetching source code from GitHub, building a Docker image, pushing the image to Docker Hub, and deploying the updated website on a separate deployment server.

The project uses a Jenkins Controller and two independent Jenkins agents: a Build Agent and a Deployment Agent.

## Objectives

- Understand and implement CI/CD concepts.
- Configure Jenkins on an AWS EC2 instance.
- Connect separate Jenkins build and deployment agents.
- Automate Docker image creation and publishing.
- Deploy a website using Docker containers.
- Demonstrate application updates through automated redeployment.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Jenkins | CI/CD automation |
| Git & GitHub | Version control and source code |
| Docker | Containerization |
| Docker Hub | Docker image repository |
| Nginx | Web server |
| HTML & CSS | Website development |
| Groovy | Jenkins pipeline scripting |

## System Architecture

The project consists of three AWS EC2 instances:

1. **Jenkins Controller**
   - Hosts the Jenkins dashboard.
   - Manages pipeline execution.
   - Connects to GitHub.
   - Coordinates both Jenkins agents.

2. **Build Agent**
   - Checks out source code from GitHub.
   - Builds the Docker image.
   - Authenticates with Docker Hub.
   - Pushes the Docker image to Docker Hub.

3. **Deployment Agent**
   - Pulls the latest Docker image.
   - Stops and removes the previous container.
   - Runs the updated container.
   - Verifies the deployment.

## CI/CD Workflow

1. Source code is stored in GitHub.
2. Jenkins retrieves the Jenkinsfile from the repository.
3. The Build Agent checks out the latest source code.
4. Docker builds an image using the Dockerfile.
5. The image is tagged and pushed to Docker Hub.
6. The Deployment Agent pulls the latest image.
7. The old application container is replaced.
8. The updated website is deployed and verified.

## Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## Docker Configuration

The Dockerfile uses the lightweight Nginx Alpine image.

```dockerfile
FROM nginx:alpine

COPY index.html style.css /usr/share/nginx/html/

EXPOSE 80
```

## Deployment Configuration

The application runs inside a Docker container with the following configuration:

- Container name: `company-website`
- Container port: `80`
- Host port: `9090`
- Web server: Nginx

The deployed website can be accessed using:

```text
http://DEPLOYMENT-SERVER-PUBLIC-IP:9090
```

Replace the placeholder with the Deployment Agent's public IP address.

## Jenkins Pipeline Stages

### Build Agent Tasks
- Checkout
- Docker Image Build
- Docker Hub Login
- Docker Image Push

### Deployment Agent Tasks
- Check Deployment Server
- Pull Latest Image
- Stop Old Container
- Run New Container
- Verify Deployment

## Testing and Verification

The project was tested through the following steps:

- Verified Jenkins Controller and both agents were online.
- Successfully executed the Jenkins pipeline.
- Verified Docker images and tags in Docker Hub.
- Confirmed the application container was running on the Deployment Agent.
- Accessed the deployed website through the browser.
- Modified the website source code in GitHub.
- Triggered the pipeline again.
- Verified that the updated website was successfully redeployed.

## Results

The project successfully demonstrates an end-to-end CI/CD workflow using Jenkins with separate build and deployment agents.

The pipeline automates Docker image building, publishing, and deployment, reducing the need for manual deployment steps.

A successful second pipeline execution confirmed that application changes could be deployed through the same workflow.

## Conclusion

This project provided practical experience with CI/CD automation, Jenkins pipeline configuration, Docker containerization, GitHub integration, and cloud deployment using AWS EC2.

It demonstrates how multiple servers can work together to automate the software delivery process.

## Author

**Asin Shawkathu**

GitHub: [assassin-boop](https://github.com/assassin-boop)

Project Repository: [company-website](https://github.com/assassin-boop/company-website)

Docker Hub: [shinaeeeyoo/company-website](https://hub.docker.com/r/shinaeeeyoo/company-website)
