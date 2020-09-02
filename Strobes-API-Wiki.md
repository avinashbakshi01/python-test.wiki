# Strobes API

Strobes API is the central core API base for the Strobes product with which the Strobes frontend app communicates.


**Tech Stack**

* Python v3.6
* Django Rest Framework v3.0.6
* PostgreSQL v10.5
* Rabbitmq v3
* Elasticsearch v7.7.0
* Logstash v7.7.0


***

### Setup 

This section will help you with gathering system requirements to install the required software and set up your development environment in your local machine.

**System Requirements**

* Windows 10 64-bit: Pro, Enterprise, or Education (Build 16299 or later).
* 64 bit processor
* 6GB system RAM

**Required Softwares**

* [Docker ](https://docs.docker.com/docker-for-windows/install/)
* [Visual Studio Code ](https://code.visualstudio.com/) also install code linting extenstion pyright
* [Git](https://git-scm.com/)
* [Insomnia Core](https://insomnia.rest/)

**Required Details**
These details are required to set up your development environment 
* Strobes API GitHub access
* docker env files (.env and .tri_env files)
* development license key
* API collections of Insomnia 




**Setting up your development environment**

Follow the following steps to setup
  1. Configure Git and clone the current stable API code from the development branch.
  2. Update .env and .tri_env files with a valid license key that will be shared with you.
  4. Log into Docker private registry using the license key with the command 
     `docker login docker.strobes.co` and pass `username: AWS` and  `password: license_key` 
  3. Open Windows Powershell and run `docker-compose build` and `docker-compose up` which will build your docker containers and run it.
 
 