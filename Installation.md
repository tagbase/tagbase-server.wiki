# Download

Simply grab the most recent version from our [public release site](https://github.com/tagbase/tagbase-server/releases). You can then run the software stack in one of two ways. **We strongly recommend running the tagbase-server stack with Docker.**

# Running with Docker

[Docker](https://www.docker.com/why-docker) enables rapid simplified deployment of Tagbase by removing
all services setup and configuration e.g. PostgreSQL, tagbase-server, etc.
This is achieved via [Docker Compose](https://docs.docker.com/compose/overview/); a tool for defining and
running multi-container Docker applications.

See below for prerequisite installation requirements.

## Prerequisites

* [Git](https://git-scm.com/downloads)
* [Docker](https://www.docker.com/products/docker-desktop)
* [Docker Compose](https://docs.docker.com/compose/install/)

Either [download the latest release of tabase-server](https://github.com/tagbase/tagbase-server/releases) OR clone the source code with Git

Once you've acquired the tagbase-server source code on your workstation, you need to navigate to the source root directory e.g.

```bash
$ cd tagbase-server
```

## Configuration Management

### Ensure Docker has enough memory

**N.B.** Due to the size of the input datasets we ingest into tagbase-server, it is essential that the container running the service has sufficient available memory. **8GiB should be sufficient however you are strongly encouraged to experiment as more memory may be required.**.

[See this for Mac](https://docs.docker.com/docker-for-mac/#memory):

***MEMORY By default, Docker for Mac is set to use 2 GB runtime memory, allocated from the total available memory on your Mac. You can increase the RAM on the app to get faster performance by setting this number higher...***

[For Windows](https://docs.docker.com/docker-for-windows/#advanced):

***Memory - Change the amount of memory the Docker for Windows Linux VM uses***

### docker-compose configuration

tagbase-server relies on one simple [docker-compose configuration file named .env](https://docs.docker.com/compose/environment-variables/#the-env-file). **You must create this file in the same directory as [docker-compose.yml](https://github.com/tagbase/tagbase-server/blob/main/docker-compose.yml) before you can deploy the tagbase-server stack**. Here is an example of the required `.env` configuration

```bash
PGADMIN_DEFAULT_EMAIL=...
PGADMIN_DEFAULT_PASSWORD=...
POSTGRES_PASSWORD=...                <<<<<<<<< if you wish to change this, see note 1 below
POSTGRES_PORT=...
#SLACK_BOT_CHANNEL=..
#SLACK_BOT_TOKEN=...                 <<<<<<<<< please see note 2 below
```
**NOTE 1**: The default password can be changed here but is also needs to be changed in [tagbase_schema.sql](https://github.com/tagbase/tagbase-server/blob/main/services/postgres/tagbase_schema.sql#L12).

**NOTE 2**: See documentation for [tagbase-server and Slack integration](https://github.com/tagbase/tagbase-server/wiki/Operations#real-time-notifications)

## Deployment

To orchestrate and deploy the Tagbase services execute the following from this root directory:

```bash
# N.B. Make sure you make the relevant substitutions for the ENV VARS below
docker-compose build --build-arg POSTGRES_PASSWORD="${POSTGRES_PASSWORD}" --build-arg POSTGRES_PORT="${POSTGRES_PORT}" --build-arg NGINX_USER="${NGINX_USER}" --build-arg NGINX_PASS="${NGINX_PASS}"


# Now deploy the composition
docker-compose up
```

After a short while, you will now have a running docker composition comprising tagbase-sever (main branch), [PostgreSQL 14.X](https://www.postgresql.org) and [pgAdmin4](https://www.pgadmin.org).

See below for accessing the Web Applications.

To stop the docker-compose deployment, simply open a new terminal, navigate to the tagbase-server root directory and execute
```
$ docker-compose stop
```
You will see the services graciously shutdown.

## Tagbase Server

**N.B.** The URI's below may alternate between ***localhost*** and ***0.0.0.0*** depending on whether your workstation is Windows (localhost) or Linux/Mac (0.0.0.0)

Navigate to `http://localhost:5433/${version}/ui/` to see the tagbase-server UI running.
**It will really help for you to read the API documentation provided in the Web Application.**
Using the `/ingest` API, you can execute the following commands to initiate a primitive test
ingestion of some sample `eTUFF-sailfish-117259.txt` data present on the server.

using curl...

```bash
curl -X GET --insecure -u tagbase:tagbase --header 'Accept: application/json' 'https://localhost/tagbase/api/v0.7.0/ingest?file=file%3A%2F%2F%2Fusr%2Fsrc%2Fapp%2Fdata%2FeTUFF-sailfish-117259.txt'
```
..,. result
```bash
{
  "code": "200",
  "elapsed": "0.05",
  "message": "Asynchronously ingesting 1 file(s) into Tagbase DB."
}
```

...or using a Request URL

```bash
https://localhost/tagbase/api/v0.7.0/ingest?file=file%3A%2F%2F%2Fusr%2Fsrc%2Fapp%2Fdata%2FeTUFF-sailfish-117259.txt
```

**N.B.** The REST server is capable of ingesting data over `file`, `ftp`, `http` and `https` protocols.

## pgAdmin

Navigate to [https://localhost/pgadmin4](https://localhost/pgadmin4) and enter

**username** ***tagbase***
**password** ***tagbase***

You can now:

* Add New Server
* General Tab --> name: tagbase
* Connection Tab --> Host name/address: postgres
* Connection Tab --> Port: 5432
* Connection Tab --> Maintenance database: postgres
* Connection Tab --> Username: ...

On the left hand side navigation panel, you will now see the persistent connection to the tagbase database.

### Generating Materialized views

Upon successful ingestion of files into Tagbase, you are required to generate materialized views in order to
access the 'application ready' tagbase data.

**N.B.** Previously, it was necessary to execute a data migration command which essentially
populated initial staging data around the DB. This is now managed by a trigger such that
all we need to worry about it generating materialized views.

[PostgreSQL Materialized Views](https://www.postgresql.org/docs/current/static/rules-materializedviews.html)
extend the concept of database views; virtual tables which represent data of the underlying tables,
to the next level that allows views to store data physically, and we call those views materialized views.
A materialized view caches the result of a complex expensive query and then allows you to refresh this result periodically.

You can generate the Tagbase materialized views by opening [tagbase-materialized-views.sql](https://github.com/tagbase/tagbase-server/blob/main/services/postgres/tagbase-materialized-views.sql)

... and executing the contents as a query within the pgAdmin4 Query Tool.

Similar to the ingestion and migration routines, generation of the materialized views may take a while so be patient. Once it has completed however, you can browse the materialized views.

**N.B.** It should be noted that materialized views can only be generated once... this process should not be executed every time a file is ingested!

# Running Manually (To be updated)

See https://wiki.earthdata.nasa.gov/display/OIIP/Manual+Installation+of+tagbase-server (Link not active right now)