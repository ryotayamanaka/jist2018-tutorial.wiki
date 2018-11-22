[[Home]]

This procedure is tested on Ubuntu 18.04, but you can follow this in other OS environments, as long as Docker is installed.

### Docker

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

### Scripts

Pull this git repository.

    $ git clone https://github.com/ryotayamanaka/jist2018-tutorial.git

### Triplestore (Oracle Database)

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

    $ docker run --name oracle-rdf \
      -p 1521:1521 -e ORACLE_PWD=Welcome1 \
      -v $PWD/jist2018-tutorial:/opt/jist2018-tutorial \
      oracle/database:12.2.0.1-ee

Configure the database as a triplestore.

    $ docker exec -it oracle-rdf \
      sqlplus sys/Welcome1@ORCLPDB1 as sysdba \
      @/opt/jist2018-tutorial/scripts/setup.sql

### SPARQL Endpoint (Fuseki)

Download Oracle Support for Apache Jena and Fuseki (rdf_.._2018_09_25.zip) from [here](https://www.oracle.com/technetwork/database-options/spatialandgraph/downloads/index-156999.html), and extract it.

    $ unzip rdf_.._2018_09_25.zip -d oracle-support

Set database connection information and run Fuseki.

    $ cd oracle-support/fuseki
    $ vi config-oracle.ttl
    .. SERVICE_NAME=orclpdb1
    $ ./fuseki-server --config config-oracle.ttl --port 3030

Open web browser and go to http://localhost:3030.

### SQL Client (SQL Developer)

Download SQL Developer from [here](https://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html).

Go to Connections tab and create a new database connection clicking "+" icon.
* Connection Name: jist2018-tutorial
* Username: rdfuser
* Hostname: <ip_address>
* Port: 1521
* Service Name: orclpdb1

Connect the database.