Follow the installation steps below to install the first pre-release of LibreCat. The installation steps
below assume a [CentOS](https://www.centos.org/) based installation. 

### Download

LibreCat is still under heavy development. In the next months, until September 1st 2016, the development teams
will work towards a first release of the software. Until that date it is advised to install the 
'dev' branch of LibreCat available at: https://github.com/LibreCat/LibreCat/tree/dev

    $ sudo bash
    # cd /opt
    # git clone https://github.com/LibreCat/LibreCat.git librecat

### Prereqs

To be able to compile LibreCat and run the system some RPM packages are require, which can be installed
with the 'yum' command:

    # yum install -y expat-devel expat openssl-devel openssl libxml2 libxml2-devel \
                     libxslt libxslt-devel gdbm gdbm-devel ImageMagick mysql mysql-server \
                     mysql-devel mysql-libs libgearman libgearman-devel gearmand

### Installation steps
Install the MySQL database:

```bash
chkconfig --level 2345 mysqld on
service mysqld start
/usr/bin/mysqladmin -u root password '<NEWPASSWORD>'
```

Install the Gearman daemon:

```bash
chkconfig --level 2345 gearmand on
service gearmand start
```

Install a 1.4.X version of ElasticSearch. Older 0.9 versions of ElasticSearch shipped by CentOS for example **will not work**.

```bash
cat > /etc/yum.repos.d/elasticsearch-1.4.repo <<EOF
[elasticsearch-1.4]
name=Elasticsearch repository for 1.4.x packages
gpgkey=http://packages.elasticsearch.org/GPG-KEY-elasticsearch
enabled=1
baseurl=http://packages.elasticsearch.org/elasticsearch/1.4/centos
gpgcheck=1
EOF
```

```bash
sudo yum install -y java-1.7.0-openjdk elasticsearch
chkconfig --add elasticsearch
service elasticsearch start
```

Edit your .profle and specify the path to your LibreCat installation:

```bash
# Edit .profile add :
# BEGIN TEXT vvvvvvvvvvvvvvv
   export LIBRECATHOME=~/LibreCat
   export PERLHOME=/usr
   export PATH=${LIBRECATHOME}/local/bin:${PERLHOME}/bin:${PATH}
   export PERL5LIB=${LIBRECATHOME}/local/lib/perl5:${LIBRECATHOME}/lib
# END TEXT ^^^^^^^^^^^^^^^
# Reload the .profile file
source ~/.profile
```

Go into the LibreCat directory and install all packages with Carton:

```bash
cd $LIBRECATHOME
cpan App::cpanminus
cpanm Carton
carton install
```

Create the MySQL databases and tables:

```bash
mysql -u root -p < devel/mysql.sql
mysql -u root -p librecat_system < devel/librecat_system.sql
mysql -u root -p librecat_backup < devel/librecat_backup.sql
mysql -u root -p librecat_metrics < devel/librecat_metrics.sql
```

Generate the GUI forms:

```bash
bin/generate_forms.pl
```

Create a basic setup of the database:

```bash
./index.sh drop
./index.sh create
```

Create a copy of the local settings and change it as needed:

```bash
cp catmandu.local.yml-example catmandu.local.yml
```

### Start the daemon

Boot the development server Your application is now running on http://localhost:5001

```bash
./boot.sh
```

In the web application a super user 'einstein' is available with password 'einstein'.