[[Home]] >

The following procedure is tested on Ubuntu 18.04,
but you can follow this in other OS environments,
as long as Docker is installed.

## Docker

Add the OS user to docker group and login again to the console.

    $ sudo groupadd docker
    $ sudo usermod -aG docker $USER
    $ exit

Install docker via apt.

    $ sudo apt update
    $ sudo apt install docker.io
    $ sudo systemctl start docker
    $ docker --version
    Docker version 18.06.1-ce, build e68fc7a

Configure Docker to start on boot.

    $ sudo systemctl enable docker

## Tutorial Scripts

Pull this git repository.

    $ git clone https://github.com/ryotayamanaka/jist2018-tutorial.git

## Triplestore (Oracle Database)

Get Dockerfile for building images for Oracle products.

    $ mkdir oracle
    $ cd oracle
    $ git clone https://github.com/oracle/docker-images.git

Download Oracle Database (linuxx64_12201_database.zip) from [here](https://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html), and put it in this directory.

    $ mv linuxx64_12201_database.zip \
      ~/oracle/docker-images/OracleDatabase/SingleInstance/dockerfiles/12.2.0.1/

Build docker image (needs 4GB memory) for Oracle Database.

    $ cd ~/oracle/docker-images/OracleDatabase/SingleInstance/dockerfiles/
    $ bash buildDockerImage.sh -v 12.2.0.1 -e

Launch Oracle Database on a docker container.

    $ cd
    $ docker run --name oracle-rdf \
      -p 1521:1521 -e ORACLE_PWD=Welcome1 \
      -v $PWD/jist2018-tutorial:/opt/jist2018-tutorial \
      oracle/database:12.2.0.1-ee

Ctl+C to exit and start it again.

    $ docker start oracle-rdf

Configure the database as a triplestore.

    $ docker exec -it oracle-rdf \
      sqlplus sys/Welcome1@ORCLPDB1 as sysdba \
      @/opt/jist2018-tutorial/scripts/setup.sql

## SPARQL Endpoint (Fuseki)

Download Oracle Support for Apache Jena and Fuseki (rdf_.._2018_09_25.zip) from [here](https://www.oracle.com/technetwork/database-options/spatialandgraph/downloads/index-156999.html), and extract it.

    $ sudo apt-get install unzip
    $ unzip rdf_.._2018_09_25.zip -d tools

Set database connection information and run Fuseki.

    $ cd tools/fuseki

    $ vi run/shiro.ini
    #/$/** = localhostFilter
    /$/server = anon
    $/** = localhostFilter
    
    $ vi config-oracle.ttl
    .. SERVICE_NAME=orclpdb1

    $ ./fuseki-server --config config-oracle.ttl --port 3030

Open web browser and go to http://<ip_address>:3030.

## Graph Databases (PGX and Neo4j)

Install JDK 8.

    $ sudo apt install openjdk-8-jre-headless
    $ sudo vim /etc/java-8-openjdk/accessibility.properties
    #assistive_technologies=org.GNOME.Accessibility.AtkWrapper

Install PGX.

    $ unzip pgx-2.7.0-server.zip -d pgx
    $ alias pgx=$HOME/pgx/pgx-2.7.0/bin/pgx
    $ pgx --version
    PGX Shell 2.7.0

Install Neo4j.

## Auto Start

Create a script to launch necessary tools.

`start.sh`

    #!/bin/bash
    
    docker start oracle-rdf

    sleep 120

    cd ~/tools/fuseki/
    ./fuseki-server --config config-oracle.ttl --port 3030 &

Add this script as a service.

    $ chmod +x start.sh
    $ sudo vi /lib/systemd/system/jist.service

`jist.service`

    [Unit]
    Description=jist

    [Service]
    Type=simple
    ExecStart=/home/ubuntu/start.sh
    Restart=always

    [Install]
    WantedBy=multi-user.target

Enable auto start.

    $ sudo systemctl enable jist

## SQL Client (SQL Developer)

Download SQL Developer from [here](https://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html).

If you are Windows 64-bit user, please download "Windows 64-bit with JDK 8 included". If you are Mac or Linux user, please make sure that JDK 8 is installed.

Go to Connections tab and create a new database connection clicking "+" icon.
* Connection Name: rdfuser
* Username: rdfuser
* Hostname: <ip_address>
* Port: 1521
* Service Name: orclpdb1

Connect the database.

![screen shot 2018-11-26 at 00 27 01](https://user-images.githubusercontent.com/4862919/48981170-8c954480-f115-11e8-93d5-173f2962f65a.jpg)