## Getting new data into your local dev environment

> So your local development environment is up and running and a team mate provides new publications.yml, departments.yml etc. files - what do you do?

### Copy new files to docker
_"pubdev_librecat_1" and paths might be different on your system!_
```
docker cp ~/Desktop/publications.yml pubdev_librecat_1:/tmp
docker cp ~/Desktop/researchers.yml pubdev_librecat_1:/tmp
docker cp ~/Desktop/departments.yml pubdev_librecat_1:/tmp
```
### Enter running container
`docker exec -tiu root pubdev_librecat_1 env TERM=xterm bash`

### Run these commands
```
bin/librecat publication add /tmp/publications.yml
bin/librecat researcher add /tmp/researchers.yml
bin/librecat department add /tmp/departments.yml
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