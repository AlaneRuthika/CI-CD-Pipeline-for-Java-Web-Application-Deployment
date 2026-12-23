# CI/CD Pipeline for Java Web Application Deployment

## Project Overview

This project demonstrates an automated CI/CD pipeline for deploying a Java web application using GitHub Actions, SonarQube, Nexus Repository and Apache Tomcat.

Whenever code changes are pushed to the GitHub master branch, the GitHub Actions workflow automatically triggers the CI/CD pipeline.

## Tools and Technologies

- AWS EC2
- Git and GitHub
- GitHub Actions
- Java 17
- Maven
- SonarQube
- Nexus Repository
- Docker
- Apache Tomcat

## Architecture

GitHub → GitHub Actions → Maven Build and Test → SonarQube Analysis → Nexus Repository → Apache Tomcat Deployment

## Implementation Steps

1. Stored Java application source code in a GitHub repository.
2. Created three AWS EC2 instances for SonarQube, Nexus and Tomcat.
3. Installed Docker and configured SonarQube and Nexus containers.
4. Configured Apache Tomcat on a separate EC2 instance.
5. Integrated SonarQube with GitHub Actions using GitHub Secrets.
6. Configured Nexus repositories for artifact management.
7. Integrated Maven to upload generated WAR files to Nexus.
8. Automated WAR file deployment to Tomcat.
9. Verified the pipeline execution and application accessibility.

## Project Outcome

Successfully implemented an automated CI/CD workflow that builds, tests, analyzes, stores and deploys a Java web application.

The application was successfully deployed and accessed through the Tomcat server.

## Key Learnings

- CI/CD pipeline implementation
- GitHub Actions workflow automation
- SonarQube integration
- Nexus artifact management
- Docker container deployment
- AWS EC2 server configuration
- Automated Java application deployment
