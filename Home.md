# Install and Configure Jenkins Container

1. Get the _Dockerfile_ from github. In my case the URL was from [jenkins github](https://github.com/jenkinsci/docker/blob/c2d6f2122fa03c437e139a317b7fe5b9547fe49e/Dockerfile)
2. Then create **jenkins** user and don't forget to specify the user id and group id
3. Edit the _Dockerfile_ and replace the _uid_ and _gid_ `ARG` to the user id and group id you have assigned in the previous step
4. Then replace all `COPY` commands with `COPY --chown=jenkins:jenkins`
5. Then download all files from github specified with `COPY` command to the present directory
6. Add RUN command to the end of the _Dockerfile_ to add execute permission. For eg: 
`RUN chmod 744 /usr/share/jenkins/ref/init.groovy.d/tcp-slave-agent-port.groovy && \
    chmod 744 /usr/local/bin/jenkins-support && \
    chmod 744 /usr/local/bin/jenkins.sh && \
    chmod 744 /usr/local/bin/plugins.sh && \
    chmod 744 /usr/local/bin/install-plugins.sh`
7. After that save and close _Dockerfile_ and run the command `docker build -t myjenkins .`
8. Create docker-compose.yml with the following content
   `version: '3.0'
services:
  jenkins:
    container_name: my-jenkins
    image: myjenkins
    build: .
    ports:
      - '8080:8080'
    volumes:
      - /var/jenkins_home:/var/jenkins_home`

9. Create the directory `/var/jenkins_home` and change the ownership to `jenkins` user
10.Run command `docker-compose up -d`
11.Now you can access jenkins from `<ip-address>:8080`