
# Sprint 5 Report

**Group:** Rachel Eniola, Ezra Kim  
**Due Date:** [Due Date]

## 1. Goals and Tasks for the Team

### Story Points

| User Story | Story Points | Status |
| --- | ---: | --- |
| Configure Linux server and SSH security | 2 | Completed |
| Connect GitHub Actions to the Linux server | 2 | Completed |
| Verify container environment | 1 | Completed |
| Configure GitHub repository and deployment environment | 2 | Completed |
| Review and analyze existing deployment process | 1 | Completed |
| Configure server Secrets and SSL certificates | 2 | Not Completed |
| Configure automatic testing and image building | 2 | Not Completed |
| Implement and test automatic deployment | 3 | Not Completed |
| **Total** | **15** | **8 Points Completed** |

### Assignments

| Team Member | Assignment |
| --- | --- |
| Rachel & Ezra | Configure the Linux server, deployment account, and SSH security. |
| Rachel & Ezra | Connect GitHub Actions to the Linux server using GitHub Secrets. |
| Rachel & Ezra | Verify Docker, Podman, and Podman Compose functionality. |
| Rachel & Ezra | Configure GitHub authentication and prepare the project repositories on the server. |
| Rachel & Ezra | Configure the deployment environment and review the existing deployment process. |
| Rachel & Ezra | Work on implementing and testing the CI/CD pipeline. |

## 2. Work Accomplished by the Team

- Successfully connected to the Ubuntu Linux server and configured the dedicated `deployer` account with the necessary permissions.
- Generated SSH keys and configured key-based authentication to access the Linux server without entering a password.
- Configured GitHub Secrets and successfully tested SSH connections from GitHub Actions to the Linux server.
- Verified the installation of Docker, Podman, and Podman Compose and successfully ran test containers.
- Installed GitHub CLI and configured GitHub authentication on the Linux server.
- Downloaded the Arts & Culture Django project and its Infrastructure submodule onto the Linux server.
- Created the deployment directory and configured the server-specific `.env.override` file.
- Reviewed the existing deployment workflow and identified that the current deployment process builds container images directly on the Linux server.
- Identified the need to separate the image-building process from the deployment process to improve the reliability and efficiency of the CI/CD pipeline.

## 3. Log of Time Spent per Person per Sprint


### Ezra Kim

| Date | Hours | Description of Work |
| --- | --- | --- |
| Nov. 16 | 1 hr | Reviewed the remaining DevOps tasks from Sprint 4 and planned the next steps for completing the automatic deployment process. |
| Nov. 17 | 2 hrs | Connected to the Ubuntu Linux server and configured the dedicated deployer account and necessary user permissions. |
| Nov. 19 | 2 hrs 30 min | Generated SSH keys and configured key-based authentication to securely access the Linux server without entering a password. |
| Nov. 20 | 2 hrs | Configured GitHub Secrets and successfully tested the SSH connection from GitHub Actions to the Linux server. |
| Nov. 23 | 2 hrs | Verified the installation of Docker, Podman, and Podman Compose. Ran test containers to make sure the container environment was working properly. |
| Nov. 24 | 2 hrs | Installed GitHub CLI and configured GitHub authentication on the Linux server. Downloaded the Arts & Culture project and Infrastructure submodule. |
| Dec. 1 | 2 hrs 30 min | Created the deployment directory and configured the server-specific `.env.override` file. Reviewed the environment variables required for deployment. |
| Dec. 3 | 2 hrs | Reviewed the existing deployment workflow and identified the problem with building container images directly on the Linux server. Investigated how GitHub Actions could handle the image-building process instead. |

| **Total (Estimated)** | **16 hrs** | |

### Rachel Eniola



## 4. Reflections

### Connect — Ezra Kim

This sprint helped me better understand how the DevOps concepts we learned in CpS 420 can be applied to an actual software project. I was able to use my knowledge from Linux and networking classes to configure the Ubuntu server, manage user permissions, and set up SSH authentication. Configuring the deployer account and SSH keys helped me understand the importance of security when managing a remote server.

I also learned more about how GitHub Actions can communicate with a Linux server and automate the deployment process. Successfully connecting GitHub Actions to the server was an important step toward completing our CI/CD pipeline. Working with GitHub Secrets also helped me understand how sensitive information can be managed without exposing it directly in the source code.

Another important thing I learned was the difference between building a container image and deploying a container. After reviewing the existing deployment workflow, I realized that building images directly on the production server can make the deployment process less efficient. Building and testing images through GitHub Actions before deploying them to the server would help make the process more reliable.

Overall, this sprint helped me understand how Linux, SSH, GitHub Actions, Docker, Podman, and Django work together to support an application deployment.

### Connect — Rachel Eniola

[Add Rachel's personal reflection on what she learned during this sprint.]

### Inspect — Team

Our team made progress toward completing the automatic deployment process this sprint. We successfully configured the Linux server, created the deployer account, set up SSH authentication, and established a connection between GitHub Actions and the Linux server.

We also verified that Docker, Podman, and Podman Compose were working properly. We configured GitHub authentication, downloaded the necessary repositories, and prepared the deployment environment by creating the deployment directory and configuring the server-specific environment variables.

One of the challenges we identified was that the existing deployment process builds container images directly on the Linux server. This means that the server is responsible for both building and running the application. Separating these responsibilities would allow us to test and build the application before deploying it.

Although we completed many of the necessary setup tasks, the entire CI/CD pipeline is not fully functional yet. We still need to configure the server Secrets and SSL certificates, automate image building, and verify that the built images can be successfully deployed to the Linux server.

We can improve by documenting our configurations, testing each part of the deployment process individually, and making sure the application works correctly before automating the entire process.

### Adapt — Team

Our next priority is to complete the remaining tasks required for the CI/CD pipeline. We plan to configure the necessary server Secrets and SSL certificates so that the application can run securely on the Linux server.

We also plan to configure GitHub Actions to automatically run tests and build container images when changes are made to the repository. Instead of building the images directly on the Linux server, we want GitHub Actions to build the images and make them available for the server to download and run.

After completing these configurations, we will test the entire CI/CD pipeline to make sure that code changes can be automatically tested, built, and deployed successfully.

We will continue documenting our work and testing each configuration before moving on to the next step. This should help us identify problems earlier and make the deployment process easier to maintain in the future.

## 5. Team Analysis





## 3. Log of Time Spent per Person per Sprint

### Ezra Kim

| Date | Hours | Description of Work |
| --- | --- | --- |
| Nov. 16 | 1 hr 15 min | Reviewed the remaining DevOps tasks from Sprint 4 and planned the next steps for completing the automatic deployment process. |
| Nov. 17 | 2 hrs | Connected to the Ubuntu Linux server and configured the dedicated deployer account and necessary user permissions. |
| Nov. 19 | 2 hrs 30 min | Generated SSH keys and configured key-based authentication to securely access the Linux server without entering a password. |
| Nov. 20 | 2 hrs | Configured GitHub Secrets and successfully tested the SSH connection from GitHub Actions to the Linux server. |
| Nov. 23 | 2 hrs | Verified the installation of Docker, Podman, and Podman Compose. Ran test containers to make sure the container environment was working properly. |
| Nov. 24 | 2 hrs | Installed GitHub CLI and configured GitHub authentication on the Linux server. Downloaded the Arts & Culture project and Infrastructure submodule. |
| Dec. 1 | 2 hrs 30 min | Created the deployment directory and configured the server-specific `.env.override` file. Reviewed the environment variables required for deployment. |
| Dec. 3 | 2 hrs 15 min | Reviewed the existing deployment workflow and identified the problem with building container images directly on the Linux server. Investigated how GitHub Actions could handle the image-building process instead. |
| Dec. 4 | 1 hr 30 min | Reviewed the current progress and identified the remaining tasks, including server Secrets, SSL certificates, automatic image building, and CI/CD pipeline testing. |
| Dec. 5 | 1 hr | Planned: Complete the Sprint 5 report and document the completed and remaining DevOps tasks. |
| **Total (Estimated)** | **19 hrs** | |

### Rachel Eniola

