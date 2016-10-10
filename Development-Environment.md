## Getting new data into your local dev environment

> So your local development environment is up and running and a team mate provides new publications.yml, departments.yml etc. files - what do you do?

### Copy new files to docker
_"pubdev_librecat_1" and paths might be different on your system!_
```
docker cp ~/Desktop/publications.yml pubdev_librecat_1:/srv/LibreCat
docker cp ~/Desktop/researchers.yml pubdev_librecat_1:/srv/LibreCat
docker cp ~/Desktop/departments.yml pubdev_librecat_1:/srv/LibreCat
```
### Enter running container
`docker exec -ti pubdev_librecat_1 bash`

### Run these commands
~~carton exec catmandu import YAML to --bag publication --pretty 1 < /srv/LibreCat/publications.yml~~

~~carton exec catmandu import YAML to --bag researcher --pretty 1 < /srv/LibreCat/researchers.yml~~

~~carton exec catmandu import YAML to --bag department --pretty 1 < /srv/LibreCat/departments.yml~~
```
bin/librecat publication add /srv/LibreCat/publications.yml
carton exec catmandu import YAML to ElasticSearch --nodes http://searchnode:9200 --bag publication --index_name librecat -pretty 1 < /srv/LibreCat/publications.yml
bin/librecat researcher add /srv/LibreCat/researchers.yml
carton exec catmandu import YAML to ElasticSearch --nodes http://searchnode:9200 --bag researcher --index_name librecat -pretty 1 < /srv/LibreCat/researchers.yml
bin/librecat department add /srv/LibreCat/departments.yml
carton exec catmandu import YAML to ElasticSearch --nodes http://searchnode:9200 --bag department --index_name librecat -pretty 1 < /srv/LibreCat/departments.yml
```
### Edit docker-entrypoint - hide stuff
```
# mysql -u $MYSQL_USERNAME --password=$MYSQL_ROOT_PASSWORD -h mysqldb < mysql-init.sql
# ./index.sh drop
# ./index.sh create
```

### Map to local docker-entrypoint.sh
edit docker-compose.yml, add this line  
`- "~/dev/sub/pub_dev/docker-entrypoint.sh:/srv/LibreCat/docker-entrypoint.sh"`