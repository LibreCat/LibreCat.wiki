This following steps will guide you through the system requirements on **Debian Stretch**

### System Requirements

To be able to compile LibreCat and run the system some packages are require, which can be installed
with the `apt` command.


    # sudo apt update && sudo apt upgrade -y

    # sudo apt install -y libapparmor1 ca-certificates software-properties-common \
            build-essential ca-certificates wget gcc make xz-utils git imagemagick \
            libexpat1-dev libssl-dev libxml2-dev libxslt1-dev libgdbm-dev \
            zlib1g-dev curl telnet cpanminus openjdk-7-jre gearman \
            gearman-server gearman-tools libgearman-dev


### ElasticSearch

An ElasticSearch 1.X version needs to be available on the system. At this time of writing ElasticSearch 2.X, 5.X, 6.X
isn't yet supported (due to changes in the REST API and handling of facets). Follow the steps below to add
ElasticSearch 1.7 on your server:

    # wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
    # echo "deb http://packages.elastic.co/elasticsearch/1.7/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch.list
    # sudo apt update && sudo apt install -y elasticsearch

Add the ICU sorting and collations plugin:

    # /usr/share/elasticsearch/bin/plugin install elasticsearch/elasticsearch-analysis-icu/2.7.0

Make sure the ElasticSearch service starts at boot time and is up and running:

    # sudo systemctl daemon-reload
    # sudo systemctl enable elasticsearch.service

### MySQL

Install the MySQL database and set an administrative password:

    # sudo apt install -y mysql-client mysql-server mysql-utilities libmysqlclient-dev
    # sudo systemctl daemon-reload
    # sudo systemctl enable mysql
    # mysql_secure_installation

Reset the 'root' password for MySQL-DB. Don't remove the 'anonymous' user. Disallow remote 'root' login. Don't remove the 'test' database. Reload the privileges table.

It is important to tune the MySQL database for LibreCat applications. Here are some recommended settings for MySQL that need to be added to the `[mysqld]` section of the `/etc/my.cnf` file:

    key_buffer_size=1024M
    query_cache_size=50M
    query_cache_type=1
    wait_timeout = 28800
    max_allowed_packet=100M

It is very much recommended to create a large partition for the /tmp direcory (used for sorting and writing temporary files). To point the temporary directory to a new location use the `tmpdir` option in the `/etc/my.cnf` file:

    tmpdir=/mnt/scratch/tmp

Make sure this directory is writable by the mysql user. E.g.:

    # chown root:root /mnt/scratch/tmp
    # chmod 7777 /mnt/scratch/tmp

Restart the `mysql` service to make these configuration changes effective.

### Gearman

Make sure gearman will be started at boot time:

    # systemctl enable gearmand
