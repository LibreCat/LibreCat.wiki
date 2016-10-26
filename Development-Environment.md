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
`docker exec -tiu root pubdev_librecat_1 env TERM=$TERM bash`

## Fix for big data!
There is quick fix for each one of these data-files in the **fixes** sub folder. Before the import you should comment out 3 lines on each file containing `hash_array()`, `fix_too_many_departments()`, `add_citation()` related to their data. You can use this code for example for "publications":
```
sed -i 's/hash_array\(\)/#hash_array\(\)/g' fixes/update_publication.fix
sed -i 's/fix_too_many_departments\(\)/#fix_too_many_departments\(\)/g' fixes/update_publication.fix
sed -i 's/add_citation\(\)/#add_citation\(\)/g' fixes/update_publication.fix
```
and for the other two "researchers" and "departments" as well:
```
sed -i 's/hash_array\(\)/#hash_array\(\)/g' fixes/update_researcher.fix
sed -i 's/hash_array\(\)/#hash_array\(\)/g' fixes/update_department.fix
sed -i 's/fix_too_many_departments\(\)/#fix_too_many_departments\(\)/g' fixes/update_researcher.fix
sed -i 's/fix_too_many_departments\(\)/#fix_too_many_departments\(\)/g' fixes/update_department.fix
sed -i 's/add_citation\(\)/#add_citation\(\)/g' fixes/update_researcher.fix
sed -i 's/add_citation\(\)/#add_citation\(\)/g' fixes/update_department.fix
```
Do the same for other two files, **fixes/update_departments.yml** and **fixes/update_researchers.yml**.
### Run these commands
There are some checks, that are probably not necessary specially if you want to import a large number of records! 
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