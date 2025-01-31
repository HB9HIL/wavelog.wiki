Wavelog can be installed in many different ways. The easiest method is to use the Docker container, which contains all the necessary components. Alternatively, Wavelog can also be installed on a web server that uses LAMP technology (Linux, Apache, MySQL, PHP). Installing Wavelog on a Raspberry Pi is also possible.

> [!IMPORTANT]  Some wise words before you start
> 
> **Security**
> 
> Wavelog is a web application that is accessible from the internet. This means that it is important to secure > the server on which Wavelog is installed. The Wavelog Development Team is not responsible for any security > breaches that may occur due to incorrect server configuration. It is the responsibility of the server > administrator to ensure that the server is secure.
> 
> **Backups**
> 
> It is important to regularly back up the database and the files on the server. This ensures that data can be > restored in the event of a server failure. The Wavelog Development Team is not responsible for any data loss > that may occur due to lack of backups.

# System Requirements

## Hardware Requirements

The requirements for Wavelog are dependent on the amount of users and the amount of QSOs stored in the database. The following requirements are the minimum requirements for a small installation:

- 2 GB RAM
- 1 CPU Core
- 2 GB Disk Space (for the database and the web server, excluding the OS)

## Docker

For a Docker installation, you need a system with Docker and Docker Compose installed. The Docker container is based on the official PHP image and uses the Apache web server. The database is a MariaDB container. The Docker container is designed to be used in a production environment.

Follow the instructions in the [Docker Installation Guide](https://github.com/HB9HIL/wavelog/wiki/Installation-Docker)

## LAMP

- Linux (Debian, Ubuntu, CentOS, etc.)
- Apache 2.4 (nginx is supported but more complex to set up; see [here](https://github.com/HB9HIL/wavelog/wiki/Webserver-Configurations#nginx))
- MySQL 8+ or MariaDB 10.2+
- PHP 8.1+ with some extensions

Follow the instructions in the [LAMP Installation Guide](https://github.com/HB9HIL/wavelog/wiki/Installation-Linux)

