# Sprint 4 Report

**Group:** Rachel Eniola, Ezra Kim  
**Due Date:** November 14, 2026

## 1. Goals and Tasks for the Team

### Story Points

| User Story | Story Points | Status |
| --- | ---: | --- |
| Install and configure Podman | 2 | Completed |
| Work with container and image setup | 3 | Completed |
| Configure GitHub Actions | 3 | Completed |
| Set up overnight automatic updates | 2 | Completed |

### Assignments

| Team Member | Assignment |
| --- | --- |
| Rachel & Ezra | Install and configure Podman for container management. |
| Rachel & Ezra | Work on creating and managing the application container and image. |
| Rachel & Ezra | Configure GitHub Actions to help automate the deployment process. |
| Rachel & Ezra | Configure automatic updates to keep the system updated. |

## 2. Work Accomplished by the Team

- Successfully connected to the Linux server using SSH.
- Installed Podman on the Linux server.
- Reviewed the Django and Infrastructure repositories.
- Set up scheduled overnight automatic updates.
- Reviewed the existing GitHub Actions workflow and planned the automatic deployment process.

## 3. Log of Time Spent per Person per Sprint

### Ezra Kim

## 3. Log of Time Spent per Person per Sprint

### Ezra Kim

| Date | Hours | Description of Work |
| --- | --- | --- |
| Oct. 30 | 1 hr 15 min | Reviewed the Sprint 4 DevOps assignments with Rachel and discussed the next steps for working on the Linux server, Podman, automatic updates, and GitHub Actions. |
| Nov. 3 | 2 hrs | Worked on connecting to the existing Linux server using SSH. Explored the server environment and reviewed the commands needed to manage the server remotely. |
| Nov. 5 | 2 hrs 30 min | Installed Podman on the Linux server. Reviewed the installation and learned how to use Podman commands to manage containers and images. |
| Nov. 6 | 2 hrs | Reviewed the Django and Infrastructure repositories. Examined the existing container and image configuration files to understand how the application is organized for deployment. |
| Nov. 10 | 2 hrs 30 min | Worked on setting up scheduled overnight automatic updates on the Linux server. Reviewed the update settings and configured the schedule for running updates automatically. |
| Nov. 12 | 2 hrs 30 min | Reviewed the existing GitHub Actions workflow in the project repository. Studied how the workflow works and investigated how it could be used for automatic deployment to the Linux server. |
| Nov. 13 | 2 hrs 15 min | Continued planning the automatic deployment process using GitHub Actions. Reviewed the connection between the repository, container images, and Linux server, and discussed the remaining tasks with Rachel. |
| **Total** | **15 hrs** | |

### Rachel Eniola

| Date | Hours | Description of Work |
| --- | --- | --- |
| Oct. 12 | 45 min | Read the Podman documentation on images, containers, and running rootless containers. Took notes to share with Ezra. (used AI for research purposes) |
|Oct.  13 | 1 hr 15 min | Class Lecture. |
| Oct. 14 | 1 hr 12 min | Started the requirements project for an app. Defined the app idea, identified the users. (Didn't now it was group project at this point) |
| Oct. 15 | 1 hr 15 min | Attended the CpS 420 work session with Ezra. I looked up documentation and troubleshooting steps while Ezra ran the Podman commands on his laptop, and we talked through how deployment would work. |
| Oct. 16 | 1 hr | Researched how Nginx works as a web server and reverse proxy, and how it connects to Django and PostgreSQL in our project. |
| Oct. 21 | 1 hr 30 min | Continued the requirements project after fall break. Listened to Mr. Alberts interview again. Wrote the functional and non-functional requirements and put together the main use cases. |
| Oct. 22 | 1 hr 15 min | Attended the CpS 420 work session. Ezra built the Django image on his laptop while I checked the Dockerfile against the documentation, helped read error messages. |
| Oct. 23 | 1 hr | Researched and drafted my discussion post on the Fall and how it has impacted my major. |
| Oct. 24 | 30 min | Revised/proofread/responded to the discussion post(s), finished the requirements project, and submitted both before the deadline. |
| Oct. 26 | 1 hr 15 min | Researched environment variables, Podman secrets, and the configuration the application needs to run, then shared my findings with Ezra. |
| Oct. 27 | 1 hr 15 min | Class Lecture. |
| Oct. 27 | 1 hr | Researched what is needed to deploy a container to a remote server, including SSH access, open ports, and firewall settings. |
| Oct. 28 | 40 min | Researched GitHub Actions, security practices, monitoring, and automatic updates for the DevOps sprint, and organized my notes for Ezra. |
| Oct. 29 | 1 hr 15 min | Attended the CpS 420 work session. Ezra and I went over the remaining tasks before upcoming sprint and decided how to split the server deployment, GitHub Actions, and monitoring work. Met with Dr. Gothard as to where we are in the project. |
| Oct. 30 | 30 min | Met with Ezra to review the running container on his laptop. I checked it our research and helped list the next steps (fourth sprint) for deploying to the professor-provided server. Watched Gabe Smith's Github Technology Presentation |
| Oct. 31 | 2hr | Wrote up and submitted Third Sprint Assignment |

## 4. Reflections

## 4. Reflections

### Connect — Ezra Kim

This sprint helped me connect what we learned in CpS 420 about DevOps, automation, and teamwork to a real project. I was able to apply knowledge from my Linux and networking classes by connecting to the Linux server using SSH and installing Podman. This helped me better understand how to manage a server remotely and prepare it for running containers.

I also learned more about how automatic updates and GitHub Actions can make managing and deploying an application easier. Setting up scheduled overnight updates showed me how automation can reduce manual work and help keep the server updated. By reviewing the Django and Infrastructure repositories and studying the existing GitHub Actions workflow, I gained a better understanding of how code changes can eventually be deployed automatically.

### Connect — Rachel Eniola



### Inspect — Team

Our team worked on four main tasks for this sprint. We successfully connected to the existing Linux server using SSH, installed Podman, reviewed the Django and Infrastructure repositories, and configured scheduled overnight automatic updates. We also reviewed the existing GitHub Actions workflow and planned how to automate the deployment process.

One challenge was learning how to use Podman on the Linux server and understanding how the different parts of the application and infrastructure work together. Configuring automatic updates also required us to research the correct commands and settings.

Although we made progress, the automatic deployment process using GitHub Actions is not fully implemented yet. We can improve by spending more time testing our configurations, documenting the steps we take, and communicating regularly about our progress.

### Adapt — Team

Next sprint, we plan to focus on completing the automatic deployment process using GitHub Actions. Our main priority is to connect the GitHub Actions workflow to the Linux server so that changes made to the repository can be deployed with less manual work.

We also plan to continue working with Podman containers and images to make sure the application can run properly on the server. Other remaining tasks include improving server security, setting up downtime notifications, and testing the automatic update configuration.

We will continue dividing tasks between team members, documenting our work, and testing each configuration before moving on to the next step. This should help us catch problems earlier, improve our understanding of the deployment process, and work more efficiently as a team.



## 5. Team Analysis

### Throughput:



### Stability: 



### Velocity projection:



### Corrections:

