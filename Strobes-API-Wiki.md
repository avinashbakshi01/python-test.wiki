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
|   .deepsource.toml
|   .dockerignore
|   .DS_Store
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
|   huge_scanner-1.log
|   huge_scanner.log
|   huge_scanner_worker-1.log
|   huge_scanner_worker.log
|   huge_scanner_worker.pid
|   industries.json
|   initial.py
|   invitation,-1.log
|   invitation,.log
|   invitations_worker-1.log
|   invitations_worker.log
|   invitations_worker.pid
|   manage.py
|   notifications,-1.log
|   notifications,.log
|   notifications_worker-1.log
|   notifications_worker.log
|   notifications_worker.pid
|   README.md
|   reporting,-1.log
|   reporting,.log
|   reporting_worker-1.log
|   reporting_worker.log
|   reporting_worker.pid
|   requirements.txt
|   sast_util.json
|   scanner_worker-1.log
|   scanner_worker.log
|   scanner_worker.pid
|   start_api.sh
|   start_celery.sh
|
+---.circleci
|       config.yml
|
|
+---strobesAPI
|   |   celery.py
|   |   global_enums.py
|   |   settings.py
|   |   urls.py
|   |   wsgi.py
|   |   __init__.py
|   |
|   \---__pycache__
|           settings.cpython-38.pyc
|           __init__.cpython-38.pyc
|
+---notificationAPI
|       admin.py
|       apps.py
|       pagination.py
|       serializers.py
|       tasks.py
|       tests.py
|       urls.py
|       views.py
|       __init__.py
|
+---priorityAPI
|       admin.py
|       apps.py
|       tests.py
|       urls.py
|       utils.py
|       views.py
|       __init__.py
|
+---analyticsAPI
|       admin.py
|       apps.py
|       pagination.py
|       permissions.py
|       serializers.py
|       tests.py
|       urls.py
|       views.py
|       __init__.py
|
+---bugsAPI
|   |   admin.py
|   |   apps.py
|   |   pagnation.py
|   |   permissions.py
|   |   serializers.py
|   |   tasks.py
|   |   tests.py
|   |   urls.py
|   |   views.py
|   |   __init__.py
|   |
|   \---utils
|           cve_util.py
|           cwe_util.py
|           priority_util.py
|           references_util.py
|           sla_util.py
|           tags_util.py
|           __init__.py
|
+---connectorsAPI
|   |   admin.py
|   |   apps.py
|   |   enums.py
|   |   pagination.py
|   |   permissions.py
|   |   tasks.py
|   |   tests.py
|   |   urls.py
|   |   __init__.py
|   |
|   +---helpers
|   |   |   __init__.py
|   |   |
|   |   +---options
|   |   |       cloud.py
|   |   |       sast.py
|   |   |       __init__.py
|   |   |
|   |   \---validators
|   |       |   __init__.py
|   |       |
|   |       +---asset_inventory
|   |       |       aws.py
|   |       |       base.py
|   |       |       nessus_asset_inventory.py
|   |       |       nexpose_asset_inventory.py
|   |       |       __init__.py
|   |       |
|   |       +---misc
|   |       |       base.py
|   |       |       docker_registry.py
|   |       |       git.py
|   |       |       svn.py
|   |       |       __init__.py
|   |       |
|   |       +---notification
|   |       |       base.py
|   |       |       flock.py
|   |       |       slack.py
|   |       |       smtp.py
|   |       |       __init__.py
|   |       |
|   |       +---scanner
|   |       |   |   base.py
|   |       |   |   __init__.py
|   |       |   |
|   |       |   +---cloud
|   |       |   |       cloudmapper.py
|   |       |   |       common.py
|   |       |   |       prowler.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   +---container
|   |       |   |       anchore.py
|   |       |   |       common.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   +---dast
|   |       |   |       burp_rest_api.py
|   |       |   |       common.py
|   |       |   |       zap_inbuilt.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   +---network
|   |       |   |       common.py
|   |       |   |       nessus.py
|   |       |   |       nexpose.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   \---sast
|   |       |           appknox_sast.py
|   |       |           common.py
|   |       |           sonar_qube.py
|   |       |           spotbugs.py
|   |       |           __init__.py
|   |       |
|   |       \---tracker
|   |               base.py
|   |               __init__.py
|   |
|   +---serializers
|   |       asset_inventory_serializers.py
|   |       genaral_serializers.py
|   |       misc_serializers.py
|   |       notification_serializers.py
|   |       scanner_serializers.py
|   |       task_based_serializers.py
|   |       tracker_serializers.py
|   |       __init__.py
|   |
|   +---templatetags
|   |       custom_tags.py
|   |       __init__.py
|   |
|   +---utils
|   |   |   asset_utils.py
|   |   |   generate_pdf_report.py
|   |   |   notify_scan_results.py
|   |   |   report_results.py
|   |   |   track_results.py
|   |   |   __init__.py
|   |   |
|   |   +---bug_tracker
|   |   |   |   __init__.py
|   |   |   |
|   |   |   +---bugzilla
|   |   |   |       bugzilla_util.py
|   |   |   |       __init__.py
|   |   |   |
|   |   |   \---jira
|   |   |           jira_keys.json
|   |   |           jira_oauth_config.py
|   |   |           __init__.py
|   |   |
|   |   +---misc
|   |   |   |   docker_image_validator.py
|   |   |   |   vcs_validators.py
|   |   |   |   __init__.py
|   |   |   |
|   |   |   \---aws
|   |   |           aws_util.py
|   |   |           regions.txt
|   |   |           __init__.py
|   |   |
|   |   +---notification
|   |   |   |   __init__.py
|   |   |   |
|   |   |   \---slack
|   |   |           slack_oauth_config.py
|   |   |           __init__.py
|   |   |
|   |   +---report_parsers
|   |   |       burp_xml_report_parser.py
|   |   |       nessus_xml_report_parser.py
|   |   |       nexpose_xml_report_parser.py
|   |   |       qualys_xml_report_parser.py
|   |   |       __init__.py
|   |   |
|   |   \---scanner
|   |       |   task_util.py
|   |       |   __init__.py
|   |       |
|   |       +---external
|   |       |   |   scan.py
|   |       |   |   __init__.py
|   |       |   |
|   |       |   +---appknox
|   |       |   |       appknox_util.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   +---burpsuite
|   |       |   |       burpsuite_util.py
|   |       |   |       sample_raw_response.json
|   |       |   |       __init__.py
|   |       |   |
|   |       |   +---nessus
|   |       |   |       add_scan_body.json
|   |       |   |       nessus_util.py
|   |       |   |       __init__.py
|   |       |   |
|   |       |   \---nexpose
|   |       |           exceptions.py
|   |       |           nexpose_util.py
|   |       |           output.txt
|   |       |           utils.py
|   |       |           __init__.py
|   |       |
|   |       +---internal
|   |       |       scan.py
|   |       |       scanner_url_utils.py
|   |       |       spotbugs_result_parser.py
|   |       |       __init__.py
|   |       |
|   |       \---triangulum
|   |           |   analyzers.proto
|   |           |   analyzers_pb2.py
|   |           |   analyzers_pb2_grpc.py
|   |           |   analyzers_service.proto
|   |           |   analyzers_service_pb2.py
|   |           |   analyzers_service_pb2_grpc.py
|   |           |   scan.py
|   |           |   __init__.py
|   |           |
|   |           \---helpers
|   |               +---scan_arguments
|   |               |       anchore.py
|   |               |       bandit.py
|   |               |       brakeman.py
|   |               |       cloudmapper.py
|   |               |       dependency_scanner.py
|   |               |       docker_helper.py
|   |               |       eslint.py
|   |               |       flaw_finder.py
|   |               |       gitleaks.py
|   |               |       go_sec.py
|   |               |       nodejs_scan.py
|   |               |       phpcs.py
|   |               |       prowler.py
|   |               |       scs.py
|   |               |       spotbugs.py
|   |               |       trivy.py
|   |               |       vcs_helper.py
|   |               |       zap_inbuilt.py
|   |               |       __init__.py
|   |               |
|   |               \---scan_results
|   |                       normalizer_util.py
|   |
|   \---views
|           configuration_views.py
|           genaral_views.py
|           task_views.py
|           __init__.py
|
+---mainAPI
|   |   admin.py
|   |   apps.py
|   |   pagination.py
|   |   permissions.py
|   |   serializers.py
|   |   tasks.py
|   |   tests.py
|   |   urls.py
|   |   views.py
|   |   __init__.py
|   |
|   +---helpers
|   |   |   __init__.py
|   |   |
|   |   +---asset_merger
|   |   |       exceptions.py
|   |   |       merger.py
|   |   |       __init__.py
|   |   |
|   |   +---migrator
|   |   |       exceptions.py
|   |   |       migrator_util.py
|   |   |       __init__.py
|   |   |
|   |   \---notification
|   |           flock.py
|   |           slack.py
|   |           __init__.py
|   |
|   +---management
|   |   \---commands
|   |           update_dependent_records.py
|   |
|   +---migrations
|   |       0001_initial.py
|   |       __init__.py
|   |
|   +---models
|   |   |   analytics_models.py
|   |   |   bugs_models.py
|   |   |   connectors_models.py
|   |   |   main_models.py
|   |   |   notification_models.py
|   |   |   __init__.py
|   |   |
|   |   \---__pycache__
|   |           main_models.cpython-38.pyc
|   |           __init__.cpython-38.pyc
|   |
|   +---signals
|   |       analytics.py
|   |       bugs.py
|   |       connectors.py
|   |       main.py
|   |       notification.py
|   |       __init__.py
|   |
|   +---utils
|   |       custom_exception_handler.py
|   |
|   \---__pycache__
|           __init__.cpython-38.pyc
|
+---logstash
|       logstash.conf
|
+---nginx
|       Dockerfile
|       nginx.conf
+---rabbitmq_config
|       rabbitmq.conf
|
+---media
|   +---agent_files
|   |       docker-compose.yml
|   |       yaml_parser.py
|   |
|   +---bug_attachments
|   |       Bug-SP007W2-A002-ERR.png
|   |       Bug-SP007W2-A002-ERR_A7f8eWT.png
|   |       Bug-SP007W2-A002-ERR_D42lr7p.png
|   |       Bug-SP007W2-A002-OK.png
|   |       Bug-SP007W2-A002-OK_3.png
|   |       Bug-SP007W2-A002-OK_aGBwoPS.png
|   |       Bug-SP007W2-A002-OK_c02CF2H.png
|   |       Bug-SP007W2-A002-OK_cXHiu1N.png
|   |       Bug-SP007W2-A002-OK_F9W9vzt.png
|   |       Bug-SP007W2-A002-OK_FF4isdD.png
|   |       Bug-SP007W2-A002-OK_HD4tNDm.png
|   |       docker-compose.yml
|   |       docker-compose_M3DfLq7.yml
|   |       qa1.strobes.wsa-apps.com_organizations_8c43c2e0-6b14-4c28-8983-6f01c9ece_oqOB4bT.png
|   |       qa1.strobes.wsa-apps.com_organizations_8c43c2e0-6b14-4c28-8983-6f01c9ece_PjM3DMO.png
|   |       Screenshot_from_2020-08-13_14-19-00.png
|   |       Screenshot_from_2020-08-13_14-19-00_Ue1YsAs.png
|   |       Screenshot_from_2020-08-19_13-32-10.png
|   |       Screenshot_from_2020-08-19_13-32-10_iih5ZBl.png
|   |       Screenshot_from_2020-08-20_10-50-25.png
|   |       Screenshot_from_2020-08-20_10-50-29.png
|   |       TagFilterAPI_without_tags.png
|   |       TagFilterAPI_without_tags_LFeJdox.png
|   |       TagFilterAPI_with_tags.png
|   |       TagFilterAPI_with_tags_2gtm43O.png
|   |       TagFilterAPI_with_tags_Dpyyvt0.png
|   |       TagFilterAPI_with_tags_gnAGE2m.png
|   |       TagFilterAPI_with_tags_ITJT4eH.png
|   |       TagFilterAPI_with_tags_jgs5ckz.png
|   |       tri_env
|   |       tri_env_sWddiHg
|   |
|   +---fonts
|   |       gijgo-material.eot
|   |       gijgo-material.ttf
|   |       gijgo-material.woff
|   |       Mark Simonson - Proxima Nova Alt Black-webfont.svg
|   |       Mark Simonson - Proxima Nova Alt Black-webfont.ttf
|   |       Mark Simonson - Proxima Nova Alt Black-webfont.woff
|   |       Mark Simonson - Proxima Nova Alt Black-webfont.woff2
|   |       Mark Simonson - Proxima Nova Alt Bold-webfont.eot
|   |       Mark Simonson - Proxima Nova Alt Bold-webfont.svg
|   |       Mark Simonson - Proxima Nova Alt Bold-webfont.ttf
|   |       Mark Simonson - Proxima Nova Alt Bold-webfont.woff
|   |       Mark Simonson - Proxima Nova Alt Bold-webfont.woff2
|   |       Mark Simonson - Proxima Nova Alt Condensed Semibold-webfont.eot
|   |       Mark Simonson - Proxima Nova Alt Condensed Semibold-webfont.svg
|   |       Mark Simonson - Proxima Nova Alt Condensed Semibold-webfont.ttf
|   |       Mark Simonson - Proxima Nova Alt Regular-webfont.eot
|   |       Mark Simonson - Proxima Nova Alt Regular-webfont.svg
|   |       Mark Simonson - Proxima Nova Alt Regular-webfont.ttf
|   |       Mark Simonson - Proxima Nova Alt Regular-webfont.woff
|   |       Mark Simonson - Proxima Nova ScOsf Thin-webfont.eot
|   |       Mark Simonson - Proxima Nova ScOsf Thin-webfont.svg
|   |       Mark Simonson - Proxima Nova ScOsf Thin-webfont.ttf
|   |       Mark Simonson - Proxima Nova ScOsf Thin-webfont.woff
|   |       Mark Simonson - Proxima Nova Semibold-webfont.eot
|   |       Mark Simonson - Proxima Nova Semibold-webfont.svg
|   |       Mark Simonson - Proxima Nova Semibold-webfont.ttf
|   |       Mark Simonson - Proxima Nova Semibold-webfont.woff2
|   |       Mark Simonson - Proxima Nova Thin-webfont.eot
|   |       Mark Simonson - Proxima Nova Thin-webfont.svg
|   |       Mark Simonson - Proxima Nova Thin-webfont.ttf
|   |       Mark Simonson - Proxima Nova Thin-webfont.woff
|   |       Mark Simonson - Proxima Nova Thin-webfont.woff2
|   |
|   +---images
|   |       anchore.png
|   |       arachni.png
|   |       bandit.png
|   |       brakeman.png
|   |       burprestapi.png
|   |       cloudmapper.png
|   |       dependencyscanner.png
|   |       eslint.png
|   |       flawfinder.png
|   |       gosec.png
|   |       nessus.png
|   |       nexpose.png
|   |       nodejs.png
|   |       phpcs.png
|   |       prowler.png
|   |       scs.png
|   |       sonar_qube.png
|   |       spotbugs.png
|   |       xml.png
|   |       zap.png
|   |
|   +---reports
|   |       Report.pdf
|   |       Report_71mMwD1.pdf
|   |       Report_aWVSeos.pdf
|   |       Report_nE3lxY0.pdf
|   |       Report_o2QaNKp.pdf
|   |       Report_S8ZipuY.pdf
|   |       Report_uj3Dx1X.pdf
|   |
|   \---svg
|           asset-logo.svg
|           clock.svg
|           critical-flag.svg
|           exploit-available.svg
|           high-flag.svg
|           info-flag.svg
|           low-flag.svg
|           medium-flag.svg
|           no-clock.svg
|           no-exploit.svg
|           no-patch.svg
|           patch-available.svg
|           xml.svg
|
+---templates
|   +---email
|   |       all_email_notifications.html
|   |       invitation.html
|   |       plain_invitation.html
|   |       reset_password.html
|   |       test_mail.html
|   |
|   +---insights
|   |       daily_sla_report.html
|   |       weekly_insights.html
|   |
|   +---pdf_reports
|   |       bugs_page.html
|   |       ending_page.html
|   |       filters_page.html
|   |       index_page.html
|   |       main_report.html
|   |       opening_page.html
|   |       summary_page.html
|   |       vulnerablility_distribution.html
|   |
|   \---smtp_connector
|           scan_report.html
|
\---workers_log
    +---log
    |   |   celery1.log
    |   |   Readme.md
    |   |
    \---pid
            celery1.pid
            Readme.md

```

**StrobesAPI**
StrobesAPI helps in finding vulnerabilities in your project


This contains 
* Apps such as strobesAPI, mainAPI, bugsAPI, connectorsAPI, analyticsAPI, notificationAPI and priorityAPI
* configurations such as nginx, logstash, rabbitmq
* log files
* media files 
* templates
* Docker files such as Dockerfile and docker-compose file
* Environmental files such as .env and tri_env
* initial.py file 

**Apps**
1. strobesAPI - This is the main folder which contains heart of the project.
  * settings.py - This file contains all the settings that include INSTALLED_APPS, MIDDLEWARE, DATABASES, TEMPLATES, AUTHENTICATION_BACKENDS, JWT configs, REST_FRAMEWORK, CACHES, Celery settings, RABBITMQ settings, logstash settings, STATIC and MEDIA settings
  * urls.py - This file contains parent URLs for all the apps.
  * global_enums.py - This file contains default Enums that are required in entire project

2. mainAPI - This app contains all the models required for other apps.
  * models - This directory contains app wise files for models ie. analytics_models, bugs_models, connectors_models, notification_models and main_models.
  * migrations - Migration files are stored here.
  * signals - This directory contains app wise files for django signals.
  
**initial.py**
* This file is used at the time of initializing the project as it is included in docker-compose.yml.
* We can add any dependent code in this file.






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


