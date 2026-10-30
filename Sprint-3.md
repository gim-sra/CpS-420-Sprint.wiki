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


## 4. Reflections

### Connect — Ezra Kim

This sprint helped me connect what we learned in CpS 420 about testing, teamwork, and developing software in manageable steps. Before building the Django image with Podman, I reviewed the project's Dockerfile, Compose configuration, and Django backend to understand how the different parts work together.

By testing containers locally, I learned why it is important to verify that an application works before deploying it to a server. I also applied knowledge from my Linux and networking classes while working with the command line, testing Nginx on localhost, and investigating server configuration and environment variables.

Working with Rachel reminded me that communication and sharing progress are important parts of software engineering.

### Connect — Rachel Eniola

*Rachel: Add a personal reflection about the work you completed and how it connects to CpS 420 or other BJU courses.*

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

## 5. Team Analysis

### Throughput

Our team completed all three planned user stories during Sprint 3.

- Review existing Django and container configuration: 2 points
- Build the Django image using Podman: 3 points
- Get the container running locally: 3 points

**Total Throughput: 8 story points**

### Stability

The number of bugs introduced after each push has not yet been confirmed.

**Running Bug Total: [Enter actual number]**

### Velocity Projection

Based on our Sprint 3 performance, we estimate that our team can complete approximately 8 story points during the next sprint.

Our main focus will be deploying the application to the remote server and implementing security and automation features.

**Projected Velocity: 8 story points**

### Corrections

[Add the professor's feedback from the previous sprint and explain what changes the team made.]