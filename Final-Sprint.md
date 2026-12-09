
# Sprint 5 Report

**Group:** Rachel Eniola, Ezra Kim  
**Due Date:** December 5th, 2026

## 1. Goals and Tasks for the Team

### Story Points for Sprint 5

| User Story | Story Points | Status |
| --- | ---: | --- |
| Configure Linux server and SSH security | 2 | Completed |
| Connect GitHub Actions to the Linux server | 2 | Completed |
| Verify container environment | 1 | Completed |
| Configure GitHub repository and deployment environment | 2 | Completed |
| Review and analyze existing deployment process | 1 | Completed |
| Configure server Secrets and SSL certificates | 2 | Completed |
| Configure automatic testing and image building | 2 | Completed |
| Implement and test automatic deployment | 3 | Completed |
| **Total** | **15** | **15 Points Completed** |


## Velocity Summary: Sprints 1–5

| Sprint | Main Work Completed | Points |
| --- | --- | ---: |
| 1 | Backend code review | Not pointed |
| 2 | Understood the backend, wrote up the review, drafted server requirements | 8 |
| 3 | Reviewed configuration, built the Django image, ran the container locally | 8 |
| 4 | Podman setup, container and image work, GitHub Actions configuration, overnight updates | 10 |
| 5 | Server and SSH security, secrets and SSL, automated testing, image building and deployment | 15 |
| **Total** | | **41** |

**Average velocity:** about 10 points per pointed sprint 

### Assignments

| Team Member | Assignment |
| --- | --- |
| Rachel & Ezra | Configure the Ubuntu server, deployment account, and SSH security. |
| Rachel & Ezra | Configure GitHub Secrets and connect GitHub Actions to the Linux server. |
| Rachel & Ezra | Verify Docker, Podman, and Podman Compose functionality. |
| Rachel & Ezra | Configure GitHub authentication and prepare the project repositories. |
| Rachel & Ezra | Configure server environment variables, Secrets, and internal SSL certificates. |
| Rachel & Ezra | Review and improve the existing deployment process. |
| Rachel & Ezra | Configure automated testing and Docker image building through GitHub Actions. |
| Rachel & Ezra | Implement automated image transfer and container deployment using Podman. |
| Rachel & Ezra | Test and verify the CI/CD pipeline and web server availability. |

## 2. Work Accomplished by the Team

- Successfully configured the Ubuntu Linux server and the dedicated `deployer` account with the necessary permissions.
- Generated SSH keys and configured secure, passwordless SSH access to the Linux server.
- Configured GitHub Secrets and successfully established an SSH connection between GitHub Actions and the Linux server.
- Verified the installation and functionality of Docker, Podman, and Podman Compose.
- Installed GitHub CLI and configured GitHub authentication on the Linux server.
- Cloned the Arts & Culture Python repository and its Infrastructure submodule onto the server.
- Created the deployment directory and configured server-specific environment variables using the `.env.override` file.
- Configured the required server Secrets and internal SSL certificates.
- Reviewed the existing Dockerfile, Compose configuration, and GitHub Actions deployment workflows.
- Identified and addressed the problem of building container images directly on the deployment server.
- Verified that automated Ruff code quality checks and Django tests were working successfully.
- Implemented automated Docker image building through GitHub Actions.
- Automated the transfer of built container images from GitHub Actions to the Ubuntu Linux server.
- Implemented automated container deployment using Podman.
- Successfully launched the Arts & Culture Django web server.
- Verified web server availability by receiving an HTTP `200 OK` response.
- Successfully implemented the CI/CD pipeline for automated testing, image building, image transfer, and container deployment.

## 3. Log of Time Spent per Person per Sprint

### Ezra Kim

| Date | Hours | Description of Work |
| --- | --- | --- |
| Nov. 16 | 1 hr | Met with Rachel and reviewed the remaining DevOps tasks from Sprint 4 and planned the automatic deployment process. |
| Nov. 17 | 1 hr 30 min | Configured the Ubuntu Linux server, deployment account, and necessary user permissions. |
| Nov. 19 | 1 hr 30 min | Set up secure SSH access, configured GitHub Secrets, and successfully tested the connection between GitHub Actions and the Linux server. |
| Nov. 23 | 1 hr 30 min | Verified Docker, Podman, and Podman Compose functionality by running test containers. |
| Nov. 24 | 1 hr | Configured GitHub authentication using GitHub CLI and cloned the Python repository and Infrastructure submodule. |
| Nov. 30 | 2 hrs | Configured server environment variables, required Secrets, and internal SSL certificates. |
| Dec. 1 | 1 hr 30 min | Reviewed existing Docker and deployment configurations and identified improvements to the deployment process. |
| Dec. 2 | 1 hr 30 min | Verified automated Ruff checks and Django tests and implemented automated Docker image building through GitHub Actions. |
| Dec. 3 | 2 hrs | Met with Rachel - Automated image transfer to the Ubuntu server and implemented automated container deployment using Podman. |
| Dec. 4 | 1 hr 30 min | Tested the CI/CD pipeline, successfully launched the Django web server, and verified server availability with an HTTP `200 OK` response. |
| Dec. 5 | 1 hr | Planned: Complete the Sprint 5 report and document the final deployment process. |
| **Total (Estimated)** | **16 hrs** | |

Total hours of the entire project: 76 hours

### Rachel Eniola

| Date | Hours | Description of Work |
| --- | --- | --- |
| Nov. 16 | 1 hr | Met with Ezra and Reviewed the remaining DevOps tasks from Sprint 4 and planned the automatic deployment process. |
| Nov. 17 | 1 hr 15 min | Class Lecture |
| Nov. 19 | 1 hr 15 min | Class Workday - Set up secure SSH access, configured GitHub Secrets, and successfully tested the connection between GitHub Actions and the Linux server. |
| Nov. 21 | 1 hr | Completed Redemption and Computing Assignment along with Qui7 (read corresponding chapter) |
| Nov. 21 | 35 min | Researched GitHub authentication using GitHub CLI and cloned the Python repository and Infrastructure submodule (shared with Ezra). |
| Dec. 1 | 2 hrs | Class Lecture |
| Dec. 1 | 1 hr 30 min | Reviewed existing Docker and deployment configurations and identified improvements to the deployment process. |
| Dec. 3 | 1 hr 15 min | Class Workday - Met with Dr. Gothard discussed remaining tasks. |
| Dec. 3 | 2 hrs | Met with Ezra - Automated image transfer to the Ubuntu server and implemented automated container deployment using Podman. |
| Dec. 4 | 45min. | Tested the CI/CD pipeline, successfully launched the Django web server, and verified server availability with an HTTP `200 OK` response. |
| Dec. 5 | 1 hr 30min | Summative Assessment - EXP. |
| Dec. 5 | 1 hr | Sprint 5 report and document the final deployment process. |
| Dec. 7 | 30 min | Sprint 5 report and document the final deployment process. |
| Dec. 8 | 45 min | Sprint 5 report and document the final deployment process. |
| **Total** | **16 hrs 20 min** | |

## Combined Time Log: Rachel Eniola

| Sprint | Total Time |
| --- | ---: |
| 2 | 16 hrs 34 min |
| 3 | 17 hrs 37 min |
| 4 | 19 hrs 35 min |
| 5 | 16 hrs 20 min |
| **Total (Sprints 2–5)** | **70 hrs 6 min** |


## 4. Reflections

### Connect — Ezra Kim

This sprint helped me better understand how the DevOps concepts we learned in CpS 420 can be applied to an actual software project. I was able to use my knowledge from Linux and networking classes to configure the Ubuntu server, manage user permissions, and set up SSH authentication. Configuring the deployer account and SSH keys helped me understand the importance of security when managing a remote server.

I also learned more about how GitHub Actions can communicate with a Linux server and automate the deployment process. Successfully connecting GitHub Actions to the server was an important step toward completing our CI/CD pipeline. Working with GitHub Secrets also helped me understand how sensitive information can be managed without exposing it directly in the source code.

Another important thing I learned was the difference between building a container image and deploying a container. After reviewing the existing deployment workflow, I realized that building images directly on the production server can make the deployment process less efficient. Building and testing images through GitHub Actions before deploying them to the server would help make the process more reliable.

Overall, this sprint helped me understand how Linux, SSH, GitHub Actions, Docker, Podman, and Django work together to support an application deployment.

### Connect — Rachel Eniola

This final sprint is where things finally started to click for me. Back in Sprint 2, I was mostly reading code and looking things up, and some days I felt like I was getting it and other days not as much. This time I could see how the pieces I had researched actually fit together, from SSH access and GitHub Secrets to building an image and deploying it with Podman. I connected this to what we learned in CpS 420 about DevOps, automation, testing, and working in small steps. I also leaned on my Linux, networking, and database classes. Seeing the work put into our server answer was very rewarding, because it showed me that all the research and troubleshooting led to something I can look back on. Personally, I learned that I don't have to understand everything right away to contribute. Researching, asking questions, and talking things through with Ezra helped me grow more confident. I'm thankful for how we worked together, and I'll take that patience and teamwork with me into future IT work.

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

### Throughput:
Our team completed 15 story points this sprint, covering all eight planned user stories. We secured the Linux server and SSH access (2 points), connected GitHub Actions to the server (2), verified the container environment (1), configured the repository and deployment environment (2), reviewed the existing deployment process (1), configured secrets and SSL certificates (2), set up automatic testing and image building (2), and implemented and tested automatic deployment (3).

### Stability:
We introduced 0 bugs after pushes this sprint, for a running total of 0. We received some pipeline (we are still working with pipeline) errors which we would just look up or research.

### Velocity projection:
This is our final sprint, so we have no next sprint to estimate. For a future team, we suggest starting deployment early even if with not much substantial research, downtime notifications, checking server security and automatic updates, and documenting the deployment process.

### Corrections:
Dr. Gothard gave us two recommendations on November 17:
1. **Connect the Flutter app to the server:** Let the other teams know to connect the Flutter app to `artsandculture.bjucps.dev` for the rest of the semester, likely using an additional `.env` file.
   - **Our action:** [talked with some teams not all]
2. **Discuss hosting options:** Talk about other hosting options for future classes at our next meeting.
   - **Our action:** [Discussed somewhat in latest class workday meeting]





