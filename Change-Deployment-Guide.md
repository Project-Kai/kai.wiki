# Change Deployment Guide

This document is to provide standard guide for deploying new changes for kai web services.

## Git Repository Setup Guide

Github currently serves as the code repository for kai web services. All deployments are done via git.

### 1. Setting up local git repository

  ```
  git init
  git add .
  git commit -m “initial version”
  git remote add origin https://github.com/Project-Kai/kai-ws.git
  git pull origin master
  git push -u origin master
  ```

### 2. Committing changes to master repository

  ```
  git add .
  git commit -m “description of change”
  git push -u origin master
  ```

### 3. Cloning from master repository to host server

  Cloning the master repository to host server is only done during initial setup of a new environment. It is not necessary to perform during a change deployment.

  ```
  git clone https://github.com/Project-Kai/kai-ws.git
  ```

### 4. Updating host server

  ```
  git pull
  ```

Back to [Home](https://github.com/Project-Kai/kai-ws/wiki).