This procedure is tested on Ubuntu 18.04, but you can follow this in other OS environments, as long as Docker is installed.

### Install Docker

Add the OS user to docker group and login again to the console.

    $ sudo groupadd docker
    $ sudo usermod -aG docker $USER
    $ exit

Install docker via apt.

    $ sudo apt-get update
    $ sudo apt install docker.io
    $ sudo systemctl start docker
    $ docker --version
    Docker version 18.06.1-ce, build e68fc7a

### Get Oracle Dockerfile

    $ mkdir oracle
    $ cd oracle
    $ git clone https://github.com/oracle/docker-images.git

### Get Scripts

Pull this repository

    $ git clone https://github.com/ryotayamanaka/jist2018-tutorial.git

### Oracle Database

Build docker image (needs 4GB memory = EC2 t2.medium) for Oracle Database.

    $ cd ~/oracle/docker-images/OracleDatabase/SingleInstance/dockerfiles/
    $ bash buildDockerImage.sh -v 12.2.0.1 -e

Run a docker container.

    $ cd
    $ sudo docker run --name oracle-rdf \
      -p 1521:1521 -e ORACLE_PWD=Welcome1 \
      -v $PWD/jist2018-tutorial:/opt/jist2018-tutorial \
      oracle/database:12.2.0.1-ee

Configure triplestore.

    $ docker exec -it oracle-rdf \
      sqlplus sys/Welcome1@ORCLPDB1 as sysdba \
      @/opt/jist2018-tutorial/scripts/setup.sql

