# VProfile — DevOps CI/CD project

Multi-tier VProfile application used for DevOps practice: Jenkins CI/CD, Ansible provisioning, Vagrant environments, Docker and AWS deployment workflows.

> This repository is a fork of [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project); full credit for the original application goes to the upstream project. The upstream README is preserved below.

## DevOps work in this fork

- **CI/CD:** Jenkins pipeline (`Jenkinsfile`) for build and deployment automation
- **Configuration management:** Ansible playbooks in `ansible/`
- **Local environments:** Vagrant setup in `vagrant/`
- **Application stack:** Spring MVC, Tomcat, MySQL, Memcached, RabbitMQ and Elasticsearch
- **Build:** Maven (`pom.xml`), JDK 17 or 21

---

# Prerequisites
#
- JDK 17 or 21
- Maven 3.9
- MySQL 8


# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql
