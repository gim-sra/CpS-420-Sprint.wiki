# Sprint 3 Report

**Group:** Rachel Eniola, Ezra Kim  
**Due Date:** October 29, 2026

## 1. Goals and Tasks for the Team

### Story Points

| User Story | Story Points | Status |
| --- | ---: | --- |
| Review existing Django and container configuration | 2 | Completed |
| Build the Django image using Podman | 3 | Completed |
| Get the container running locally | 3 | Completed |

### Assignments

| Team Member | Assignment |
| --- | --- |
| Rachel & Ezra | Upload and run the container on the server |
| Rachel & Ezra | Block remote root access |
| Rachel & Ezra | Configure GitHub Actions |
| Rachel & Ezra | Set up notifications if the server goes down |
| Rachel & Ezra | Configure automatic overnight updates |
| Rachel & Ezra | Give access to Dr. Sarah Gathered |

## 2. Work Accomplished by the Team

- Reviewed existing Django and container configuration.
- Built the Django image using Podman.
- Got the container running locally.

## 3. Log of Time Spent per Person per Sprint

### Ezra Kim

| Date | Hours | Description of Work |
| --- | --- | --- |
| Oct. 10 | 1 hr 30 min | Worked on setting up Podman and creating a test container to understand how containerization works. |
| Oct. 13 | 1 hr 15 min | Tested the Nginx container locally and checked whether the web server was accessible through localhost. |
| Oct. 15 | 1 hr 15 min | Attended the CpS 420 work session. Worked on the Podman container setup and discussed the deployment process with Rachel. |
| Oct. 17 | 1 hr 30 min | Downloaded and explored the Arts & Culture Django repository on my local computer. Reviewed the project structure and important files. |
| Oct. 20 | 1 hr 15 min | Reviewed the Django backend, Dockerfile, and Compose configuration to understand how the application is containerized. |
| Oct. 22 | 1 hr 15 min | Attended the CpS 420 work session. Built the Django application image using Podman and verified that the image was created successfully. |
| Oct. 24 | 1 hr 45 min | Reviewed the Django startup scripts, PostgreSQL configuration, and Nginx settings to understand how the containers work together. |
| Oct. 26 | 1 hr 15 min | Investigated environment variables, Podman secrets, and configuration requirements for running the application. |
| Oct. 28 | 1 hr 30 min | Inspected the existing Podman container and reviewed the steps needed to deploy the application to a remote server. |
| Oct. 29 | 1 hr 15 min | Attended the CpS 420 work session. Discussed the remaining DevOps sprint tasks, including server deployment, GitHub Actions, security, monitoring, and automatic updates. |
| Oct. 30 | 1 hr 15 min | Reviewed the sprint assignments and organized the next steps for deploying the container to the professor-provided server. |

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

### Connect — Ezra Kim

This sprint helped me connect what we learned in CpS 420 about testing, teamwork, and developing software in manageable steps. Before building the Django image with Podman, I reviewed the project's Dockerfile, Compose configuration, and Django backend to understand how the different parts work together.

By testing containers locally, I learned why it is important to verify that an application works before deploying it to a server. I also applied knowledge from my Linux and networking classes while working with the command line, testing Nginx on localhost, and investigating server configuration and environment variables.


### Connect — Rachel Eniola

During this sprint I learned a lot about how containers work, especially with Podman. I started out researching what containerization even is and how Podman compares to Docker, and then I learned how Nginx, Django, and PostgreSQL all connect inside our project. Ezra did most of the hands-on building on his laptop, but I helped by reading the documentation, checking the Dockerfile, and working through error messages with him. I also learned about environment variables, Podman secrets, and what it takes to deploy a container to a remote server, plus how GitHub Actions, security, monitoring, and automatic updates fit into DevOps. Outside of the container, I finished my requirements project and my discussion post before the October 24th deadline, and that taught me how to balance several assignments at once. Overall, I feel a lot more confident about how an application gets packaged and deployed, and I know what our next steps are for getting it onto the provided server.

### Inspect — Team

Our team completed all three planned user stories for a total of eight story points. We reviewed the existing configuration, built the Django image with Podman, and got the container running locally.

This gave us a stronger understanding of the application before deploying it to the professor-provided server.

One challenge was that understanding the Django, PostgreSQL, Nginx, and container configurations took more time than expected.

We can improve by documenting our troubleshooting steps and testing each change before moving on to the next task.

### Adapt — Team

Next sprint, we plan to divide the remaining deployment tasks into smaller steps with clear responsibilities.

Our priorities are getting the container running on the remote server, securing server access, and then setting up GitHub Actions, downtime notifications, and automatic updates.

We will communicate progress more regularly, review each other's work, and keep a running record of bugs found after pushes.

This should make it easier to identify problems early and help both team members contribute effectively.

### 5. Team Analysis

### Throughput:

Our team completed 8 story points this sprint. That covers all three planned user stories: reviewing the existing Django and container configuration (2 points), building the Django image with Podman (3 points), and getting the container running locally (3 points). Ezra handled most of the hands-on building on his laptop, while Rachel supported the work by researching the documentation, checking the Dockerfile, and helping troubleshoot errors. Most if not all work on the container was done in person, so that neither of us are confused on the others progress.

### Stability: 

We introduced 0 bugs after pushes this sprint, for a running total of 0. All of our work was done and tested locally on Ezra’s laptop, so nothing was pushed to a shared environment that could break. Next sprint, once we deploy to the server and set up GitHub Actions, we will begin tracking bugs after every push in a running log.

### Velocity projection:

We estimate that we will complete about 10 story points next sprint. The remaining work is uploading and running the container on the server, blocking remote root access, configuring GitHub Actions, setting up downtime notifications, configuring automatic overnight updates, and giving Dr. Gathered access. These tasks are new to us and may take longer than expected, so we are keeping our estimate close to what we finished this sprint.

### Corrections:

Dr. Gothard did not leave any feedback on the previous sprint, so there were no action items to correct this time. Instead, we looked back at our own work and made a few improvements on our own. We broke the remaining deployment work into smaller tasks with clear responsibilities, and we are keeping a record of our troubleshooting steps. If we receive feedback on this sprint, we will list the action items and describe our changes in the next one.