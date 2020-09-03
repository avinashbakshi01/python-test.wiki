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
* 64-bit processor
* 6GB system RAM

**Required Softwares**

* [Docker ](https://docs.docker.com/docker-for-windows/install/) (setup linux based containers)
* [Visual Studio Code ](https://code.visualstudio.com/) also install code linting extenstion pyright
* [Git](https://git-scm.com/)
* [Insomnia Core](https://insomnia.rest/)

**Required Details**

These details are required to set up your development environment and before you start development
* Strobes API GitHub access
* docker env files (.env and .tri_env files)
* development license key
* API collection


**Setting up your development environment**

Follow the following steps to setup
  1. Configure Git and clone the current stable API code from the development branch
  2. Update .env and .tri_env files with a valid license key that will be shared with you
  4. Open Windows Powershell and log into Docker private registry using the license key with the command `docker login docker.strobes.co` and pass `username: AWS` and  `password: license_key` 
  3. Then run the command `docker-compose build` and then `docker-compose up` which will build your docker containers and run it

***




### Development 
This section will give you a clear idea about the containers used in the `docker-compose.yml` file and our coding practices and development flow.

 
**Brief Introduction of our docker containers**

We have about 8 containers in our docker environment which are listed out below with a small introduction

*  `api` the strobes API is packaged in this container and served on port `8000` 
*  `postgres` database for strobes rest API is packaged in this container and served on port `5432`
*  `celery` the strobes API is packaged in this container to run async tasks and periodic tasks, the monitoring tool flower is served on `5555`
*  `triangulum`  is a microservice that acts as a bridge between various analyzers and Strobes is  packaged in this container and served on port `50051` 
*  `rabbitmq` is the messaging queue for `celery` container which should be accessible on port `5432`
*  `rabbitmq_tri` is the messaging queue for `triangulum` container which should be accessible on port `5432`
*  `logstash` is used to pre-process `api` logs before passing it to `elasticsearch` is packaged in this container and served on port `5959` 
*  `elasticsearch` is used to stream logs of `api` and `triangulum` is packaged in this container and served on port `9200` 


**Coding/Development practices**

In this section, we try to keep it open and clear about the practices for developers while coding for strobes API.

1. We recommend following [PEP 8 -- Style Guide](https://www.python.org/dev/peps/pep-0008/)
2. We use [ENUMS](https://docs.python.org/3/library/enum.html#creating-an-enum) based class which helps us access global reusable variables dynamically and also avoiding typing strings in-between code.
3. We use DRF [GenericAPIViews](https://www.django-rest-framework.org/api-guide/generic-views/) which helps us from writing multiple views in `views.py`
4. We encourage the usage of [Abstract base classes](https://docs.djangoproject.com/en/3.1/topics/db/models/#abstract-base-classes) in `models.py`
it helps reuse of common model fields.
5. We recommend using [ModelSerializer](https://www.django-rest-framework.org/api-guide/serializers/#modelserializer) this helps to keep create and update logic in one place in `serializers.py`.
6. We recommend the usage of python [classes](https://docs.python.org/3/tutorial/classes.html) whenever you have to deal with multiple functions with the same data.
7. We recommend the usage of independent python [Function](https://docs.python.org/2.0/ref/function.html) only if the usage is straight forward and doesn't involve multiple other functions.
8. Usage of [Typing](https://docs.python.org/3/library/typing.html#module-typing) is mandatory whenever there is `arg` or `kwargs` is used in a function.
9. We do not recommend using Django queries in the custom build packages and other custom files. 
10. We recommend keeping common proper validation Error patterns
11. We recommend logging for all kinds of exceptions.
12. Never delete migrations.
13. Never make changes to `models.py` without notice or discussion.
14. Writing Unit Test for Django views is mandatory.
15. Always update collections whenever there is any change in API.
16. Also document about each API in Insomnia this makes discussions less time consuming for both the backend and the frontend team. 
 
**Folder structure**

In this section, we will share our project folder structure and explain why is it this way.
```
. strobesAPI project folder 
|   .dockerignore
|   .env
|   .gitignore
|   bug_types.json
|   celerybeat-schedule
|   cloud_util.json
|   datafill.py
|   docker-compose-prod.yml
|   docker-compose.yml
|   Dockerfile
|   Dockerfile-prod
|   entrypoint.sh
|   industries.json
|   initial.py
|   manage.py
|   README.md
|   requirements.txt
|   sast_util.json
|   start_api.sh
|   start_celery.sh
|
|
+---strobesAPI
|
+---mainAPI
|
+---bugsAPI
|
+---connectorsAPI
|
+---analyticsAPI
|
+---notificationAPI
|
+---rabbitmq_config
|
+---logstash
|
+---templates
|
+---media
|
+---nginx
|       Dockerfile
|       nginx.conf
\---workers_log
```

**StrobesAPI Project Folder**

This folder contains the following folders and files 

* **strobesAPI** is our Main project folder which has `settings.py`
*  **mainAPI**, **bugsAPI**, **connectorsAPI**, **analyticsAPI**, **notificationAPI** are our internal app folders 
* configurations such as **nginx**, **logstash**, **rabbitmq**
* **worker_logs** folder contains log files related to celery (only for development env)
* **media** folder contains all static content like `images`, `svg`, `font`, and it also contains `bug_attachments ` and `reports`
* **templates** folder contains all our html templates used in PDF reports and emails 
* we also have Dockerfile and compose files like `docker-compose.yml` and `docker-compose-prod.yml` for development and production purpose.
* Environmental files such as `.env` and `.tri_env`
* `initial.py` file is used at the time of initializing the project as it is included in docker-compose.yml.


**Apps**

**strobesAPI**  - This is the main folder which contains heart of the project.
```
+---strobesAPI
|   |   celery.py
|   |   global_enums.py
|   |   settings.py
|   |   urls.py
|   |   wsgi.py
|   |   __init__.py
```
  * settings.py - This file contains all the settings that include INSTALLED_APPS, MIDDLEWARE, DATABASES, TEMPLATES, AUTHENTICATION_BACKENDS, JWT configs, REST_FRAMEWORK, CACHES, Celery settings, RABBITMQ settings, logstash settings, STATIC and MEDIA settings
  * `urls.py` - This file contains parent URLs for all the apps.
  * `global_enums.py` - This file contains default Enums that are required in the entire project



**mainAPI**  - This app contains all the models required for other apps.

```
+---mainAPI
|  
|   +---migrations
|   |       0001_initial.py
|   +---models
|   |   |   analytics_models.py
|   |   |   bugs_models.py
|   |   |   connectors_models.py
|   |   |   main_models.py
|   |   |   notification_models.py
|   |   |   __init__.py
```
  * `models `- This directory contains app wise files for models ie. analytics_models, bugs_models, connectors_models, notification_models and main_models.
  * `migrations `- Migration files are stored here.
  * `signals `- This directory contains app wise files for Django signals.
  







**Recommended usage of VCS**
* Run TestCases before pushing code to VCS.
* Always maintain/create a new feature branch whenever you start working.
* At the end of your work push the code only to your feature branch.
* Pull the latest changes from the remote development branch.
* Always merge your branch with remote development branch before raising a PR  
* Use proper commit messages including issue reference id.
* Describe what you have worked on clearly in PR while creating.

***



### API References

All API collections are documented and will available here.


