# Deploy-a-Web-App-with-CodeDeploy
I will demonstrate launch a deployment environment using AWS CloudFormation. Write deployment scripts to automate deployment commands. Deploy your web app with CodeDeploy and see it live! Implement a disaster recovery technique, roll back a deployment ! As part of a CI/CD pipeline, CodeDeploy makes software releases faster, more consistent.
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy a Web App with CodeDeploy

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codedeploy-updated)

**Author:** Darryl Brown  
**Email:** darrylbrown1991@gmail.com

---

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-27)

---

## Introducing Today's Project!

In this project, I will demonstrate launch a deployment environment using AWS CloudFormation. Write deployment scripts to automate deployment commands. Deploy your web app with CodeDeploy and see it live! Implement a disaster recovery technique, roll back a deployment ! I'm doing this project to learn as part of a CI/CD pipeline, CodeDeploy makes software releases faster, more consistent, and way less stressful.

### Key tools and concepts

Services I used were CodeDeploy, CodeBuild, CodeArtifact, IAM, EC2, S3, Github, VScode. Key concepts I learnt include deployment, deployment groups, deployment scripts.

### Project reflection

This project took me approximately 2hours. The most challenging part was manually configuring and connecting all resources properly. It was most rewarding to get through it successfully with not much error.

This project is part five of a series of DevOps projects where I'm building a CI/CD pipeline! 

---

## Deployment Environment

To set up for CodeDeploy, I launched an EC2 instance and VPC because they will make up my production environment. I need to separate my development environment where I'll write code and production environment where I am deploying the webapp so that the code i'm writing as developers don't get shown to users until i'm ready to push into production. 

Instead of launching these resources manually, I used CloudFormation. When I need to delete these resources created by CloudFormation I can simply delete the entire stack and it will delete everything within the stack. 

Other resources created in this template include networking resources like VPC and internet gateway, route tables, and subnets. They're also in the template because production environment has specific requirements around traffic that it should enable and block out. Setting up all the networking resources that will help the deployment work is common practice.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-5)

---

## Deployment Scripts

Scripts are mini-programs that automate tasks. They're essentially text files filled with commands that you'd normally type one by one in the terminal, but packaged together so they run automatically in sequence. In my project, I'm using scripts to automate deployment tasks..

The 'install_dependencies will script sets up all the software needed to run my website by installing programs (called Tomcat and Apache) that handle internet traffic and host my application. It then creates special settings that let these programs to work together, making the website accessible to visitors on the internet..

The start_server.sh will be the command-line tool for controlling services on modern Linux systems. Think of it as the master control panel for all the programs running in the background on your server. With systemctl, I can start services ("Hey Apache, time to wake up!"), stop them ("Tomcat, take a break"), check their status ("Is MySQL actually running?"), or set them to start automatically on boot. It's an essential tool for server management that gives me a standardized way to control just about any service on my Linux instance.

The stop_server.sh will safely stops web server services by first checking if they're running. It uses pgrep to check for running processes of Apache (httpd) and Tomcat, and only attempts to stop the services if they are actually active. This prevents errors that could occur from trying to stop services that aren't running.

---

## appspec.yml

Then, I wrote an appspec.yml file to essentially be an instruction manual for CodeDeploy. The key sections in appspec.yml are; 
Hooks: These are like event triggers that run at specific points in the deployment.
Files: This section maps what files go where.
Version: 0.0: This is just the format version CodeDeploy expects .
os: linux: Tells CodeDeploy we're deploying to a Linux system, not Windows.

I also updated buildspec.yml because it contains step-by-step instructions that tell CodeBuild exactly how to turn my raw code into a deployable package. In my project, it tells CodeBuild how to compile the Java application, run any tests, and then package up everything needed for deployment. The artifacts section I just edited is particularly important. It's telling CodeBuild: "After you build the app, make sure to include these additional files in the final package."

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-12)

---

## Setting Up CodeDeploy

A deployment group is a collection of EC2 instances that are grouped to deploy something together. A CodeDeploy application is like the main folder for your deployment project. It doesn't do much on its own, but it helps to organize everything related to deploying one application.

To set up a deployment group, you also need to create an IAM role to get permissions to access and manage AWS resources on your behalf. These permissions let CodeDeploy do things like accessing EC2 instances to deploy applications, reading application artifacts from S3 buckets, updating Auto Scaling groups, write CloudWatch logs about what it's doing

Tags are helpful for Flexibility, Self-documentation,  Integration. I used the tag role: webserver. CodeDeploy will use this tag to find and deploy to the correct instance.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-18)

---

## Deployment configurations

Another key setting is the deployment configuration, which affects how quickly you'd like to roll out your application. I used CodeDeployDefault.AllAtOnce, to deploys the application to all instances in the deployment group at the same time. It's the fastest option.

The CodeDeploy Agent is a software that lets your EC2 instance communicate with CodeDeploy. Whenever you initiate a deployment, it's the CodeDeploy Agent that receives the deployment instructions (scripts) from CodeDeploy and carries them out on the EC2 instance.
Setting it to update every 14 days simply makes sure the agent software is always up to date to the latest version that AWS released.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-20)

---

## Success!

A CodeDeploy deployment is represents a single update to your application, with its own unique ID and history. The difference to a deployment group, Which version of the application to deploy, Where to deploy it, How to deploy it.

I had to configure a revision location, which means the place where CodeDeploy looks to find your application's build artifacts. My revision location was my S3 URI.

To check that the deployment was a success, I visited the ec2 connected to the CodeDeploy. And clicked in the public ipv4 dns and found the webpage up and running.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_val-27)

---

## Disaster Recovery

In a project extension, I decided to rewrite script in systemctll file. The intentional error I created was a simple typo. This will cause the deployment to fail because it is not a valid command. 

I also enabled rollbacks with this deployment, which means hatting an "undo" button for my software updates.
When you deploy a new version of your application and something goes wrong, a rollback lets me quickly go back to the previous version that was working fine.

When my deployment failed, I did deployment recovery rather than a true rollback. In a rollback, it would revert to a previous known good version of the application. In a recovery, you fix the issue and deploy a new version. In production environments, true automated rollbacks are often implemented with more advanced tools. AWS CodePipeline can be configured to automatically roll back to the last successful deployment when a failure is detected, which eliminates the need for manual intervention.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-devops-codedeploy-updated_rollback-validation-upload)

---

---
