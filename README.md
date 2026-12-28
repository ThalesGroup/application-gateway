# **Overview**

The SafeNet App Gateway is designed to enable integration with unauthenticated applications that don't follow standard way of communication through SAML 2.0 or OIDC protocols. Customers would benefit with availability of a generic way to integrate with their non-standard apps. With this application gateway, the users can utilise the inbuilt features of STA like two-factor authentication, adaptive access and SSO, and bring them to their native application platforms.

Please refer to STA documentation for more information about SafeNet App Gateway. 

# **Pre-Requisites**

Install Docker-Compose

- Run this command to download docker-compose

$ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

- Apply executable permissions to the binary:

$ sudo chmod +x /usr/local/bin/docker-compose

- Test the installation.

$ docker-compose --version

# **Accessing the Image**

To load the image the 'docker pull' command should be used. The image name should be supplied with the pull command, along with a tag which corresponds to the image version number. For example:

docker pull artifactory.thalesdigital.io/docker-public/application-gateway:latest

# **How to use this image**

**Download the docker-compose.yml by using the below command:-**

wget -O- "https://raw.githubusercontent.com/ThalesGroup/application-gateway/main/docker-compose.yml" > ./docker-compose.yml

docker-compose.yml for application-gateway:

      version: "3.3"

      services:

        application-gateway:

          image: "artifactory.thalesdigital.io/docker-public/application-gateway:latest"

          container_name: application-gateway

          ports:

            - "443:9443"

            - "8443:8443"

         environment:

            # Mandatory: set these in a .env file in the same folder (see below).

            ADMIN_CONSOLE_USER: ${ADMIN_CONSOLE_USER:?set ADMIN_CONSOLE_USER in the .env file in this folder}

            ADMIN_CONSOLE_PASSWORD: ${ADMIN_CONSOLE_PASSWORD:?set ADMIN_CONSOLE_PASSWORD in the .env file in this folder}

         logging:

            driver: "json-file"

            options:

              max-file: "5"

              max-size: "50m"

        restart: always

The following environment variables are used for configuring login credentials for application-gateway Admin Console. These are mandatory and must be provided before running the container.

- ADMIN_CONSOLE_USER=... (mandatory)
- ADMIN_CONSOLE_PASSWORD=... (mandatory)

**Set the Admin Console credentials**

The Admin Console user name and password are set in a file named `.env`, in the same folder as `docker-compose.yml`. The container does not start without them.

1. In the folder that contains `docker-compose.yml`, create the file:

        nano .env

2. Type these two lines with your own values. Do not put spaces around the equal sign:

        ADMIN_CONSOLE_USER=myadmin
        ADMIN_CONSOLE_PASSWORD=your-long-random-password

3. Save the file and allow only your user to read it:

        chmod 600 .env

4. Start the agent:

        docker-compose up -d

5. Open `https://<server>:8443` and log in to the Admin Console with these values.

If you cloned this repository, you can copy `.env.example` to `.env` instead of typing the lines.

Notes:

- The file name starts with a dot, so `ls` does not show it. Use `ls -a`.
- The file contains the Admin Console password. Do not copy it to other systems or share it.
- If the password contains `$`, `#` or a space, enclose the value in single quotes, for example `ADMIN_CONSOLE_PASSWORD='ab $cd#e'`, and check that you can log in.
- If `docker-compose up` stops with "required variable ... is missing a value", the `.env` file is missing, is in another folder, or one of the two values is empty.

The default port mapping are as-

- 443:9443= serves requests from users and proxies the connection to internal services.
- 8443:8443= for configuring application-gateway(used for administrative purposes). Port 8443 should not be publicly exposed and restrict traffic to authorized networks only.
Or to allow access of Application Gateway admin console only from local server, map external port number with localhost
like : 127.0.0.1:8443:8443

# **Examine the log file of the container.**

docker logs -f application-gateway, where application-gateway is container name.

# **Documentation**

The official documentation of the SafeNet App Gateway is available at SafeNet Trusted Access (STA).
