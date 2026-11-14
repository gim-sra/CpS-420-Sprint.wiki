# Sprint 4 Report

**Group:** Rachel Eniola, Ezra Kim  
**Due Date:** November 14, 2026

## 1. Goals and Tasks for the Team

### Story Points

| User Story | Story Points | Status |
| --- | ---: | --- |
| Configure Podman | 2 | Completed |
| Work with container and image setup | 3 | Completed |
| Configure GitHub Actions | 3 | Completed |
| Set up overnight automatic updates | 2 | Completed |

### Assignments

| Team Member | Assignment |
| --- | --- |
| Rachel & Ezra | Configure Podman for container management. |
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

| Date | Hours | Description of Work |
| --- | --- | --- |
| Nov. 1 | 1 hr 15 min | Reviewed the Sprint 4 DevOps assignments with Rachel and discussed the next steps for working on the Linux server, Podman, automatic updates, and GitHub Actions. |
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
| Nov. 1 | 1 hr 15 min | Reviewed the Sprint 4 DevOps assignments with Ezra and discussed the next steps for working on the Linux server, Podman, automatic updates, and GitHub Actions. |
| Nov. 3 | 1hr. 15min. | Class Lecture |
| Nov. 3 | 1hr. 40min | Worked on connecting to the existing Linux server using SSH. Explored the server environment and reviewed the commands needed to manage the server remotely. |
| Nov. 5 | 2hr. 30min | Class Work Day - Installed Podman on the Linux server. Reviewed the installation and learned how to use Podman commands to manage containers and images. (worked on this outside of class too) |
| Nov. 6 | 2 hrs | Reviewed the Django and Infrastructure repositories. Examined the existing container and image configuration files to understand how the application is organized for deployment. |
| Nov. 7 | 1hr. 10min | Read Modern Software Engineering Chapter and took the quiz. |
| Nov. 10 | 1hr.15 min.| Class Lecture |
| Nov. 10 | 1hr. 40min | Met up with Ezra Worked on setting up scheduled overnight automatic updates on the Linux server. Reviewed the update settings and configured the schedule for running updates automatically. |
| Nov. 12 | 2 hrs 30 min | Missed class work-day met up with Ezra and reviewed the existing GitHub Actions workflow in the project repository. Studied how the workflow works and investigated how it could be used for automatic deployment to the Linux server. |
| Nov. 13 | 1 hr. 10 min | Continued planning the automatic deployment process using GitHub Actions. Reviewed the connection between the repository, container images, and Linux server, and discussed the remaining tasks with Ezra. |
| Nov. 14 | 3 hr. 10 min | Wrote the fourth sprint determined how to better meet goal with the time we have left before the final sprint. Did the spiritual discussion/reflections assignment |
| **Total** | **19 hr. 35min** | |




## 4. Reflections

### Connect — Ezra Kim

This sprint helped me connect what we learned in CpS 420 about DevOps, automation, and teamwork to a real project. I was able to apply knowledge from my Linux and networking classes by connecting to the Linux server using SSH and installing Podman. This helped me better understand how to manage a server remotely and prepare it for running containers.

I also learned more about how automatic updates and GitHub Actions can make managing and deploying an application easier. Setting up scheduled overnight updates showed me how automation can reduce manual work and help keep the server updated. By reviewing the Django and Infrastructure repositories and studying the existing GitHub Actions workflow, I gained a better understanding of how code changes can eventually be deployed automatically.

### Connect — Rachel Eniola

This sprint really helped me see how everything we've learned in CpS 420 about DevOps, automation, and teamwork actually comes together in a real project. I got to use what I've learned in my Linux and networking classes when I connected to the Linux server through SSH and installed Podman. Doing it hands-on made me feel a lot more confident about managing a server remotely and getting it ready to run containers.

I also learned how much easier automatic updates and GitHub Actions can make managing and deploying an application. Setting up scheduled overnight updates showed me how automation cuts down on manual work and keeps the server updated without anyone having to remember to do it. Going through the Django and Infrastructure repositories and studying our existing GitHub Actions workflow helped me understand how a code change can eventually be deployed automatically.

Ezra and I have been really good with communication and anything regarding our next steps with podman and the server. This sprint we met up a lot to troubleshoot, talk through the workflow, and plan our next steps to stay on track. The process has felt really manageable. Seeing how all the pieces connect has me feeling more prepared for the final sprint.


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

Our team completed 10 story points this sprint. That covers all four planned user stories: Configuring Podman (2 points), working with the container and image setup (3 points), configuring GitHub Actions (3 points), and setting up overnight automatic updates (2 points). Rachel and Ezra worked on every story together, mostly in person, so neither of us was confused about the other’s progress. We connected to the Linux server over SSH, installed Podman, reviewed the Django and Infrastructure repositories, and scheduled the automatic updates. We also reviewed the existing GitHub Actions workflow and planned how it will deploy to the server.

### Stability: 

We introduced 0 bugs after pushes this sprint, for a running total of 0. We did run into errors while trying to run the Podman container on the server. Some were permission errors, because Podman runs rootless and our user did not have access to everything the container needed. Others were image errors, because Podman could not find or pull the image from the registry name we gave it, and the container failed to start because of a port conflict. We fixed these by reading/searching the error messages, checking the Podman documentation, and testing the commands again. None of these errors came from code pushed to a shared environment, so nothing was broken for anyone else. Next sprint, once GitHub Actions deploys to the server, we will track bugs after every push in a running log.

### Velocity projection:

We estimate that we will complete about 10 story points next sprint. The remaining work is finishing the GitHub Actions workflow so it deploys to the Linux server, getting the container to run reliably on the server, improving server security, setting up downtime notifications, and testing the automatic update configuration. The deployment work is new to us, and the Podman errors showed us that troubleshooting can take longer than expected. So we are keeping our estimate the same as what we finished this sprint.

### Corrections:

We did not receive any feedback on the previous sprint, so there were no action items to correct this time. Instead, we looked back at our own work and discussed ways to improve. We discussed the remaining deployment work. We also started keeping a record of the errors we hit and the commands that fixed them, so we can solve similar problems faster. If we receive feedback on this sprint, we will list the action items and describe our changes in the next one.

