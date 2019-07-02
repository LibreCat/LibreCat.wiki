Follow the installation steps below to install the first release of LibreCat. The installation steps
below assume a [CentOS 7](https://www.centos.org/) based installation. 

### Prereqs

To be able to compile LibreCat and run the system some RPM packages are require, which can be installed
with the 'yum' command:

    # yum groupinstall -y "Development Tools"
    # yum install -y epel-release expat-devel expat openssl-devel openssl libxml2 libxml2-devel \
                     automake libxslt libxslt-devel gdbm gdbm-devel ImageMagick ghostscript \
                     libgearman libgearman-devel gearmand java-1.8.0-openjdk \
                     mariadb mariadb-server mariadb-devel mariadb-libs mailx

### ElasticSearch

An ElasticSearch 1.X version needs to be available on the system. At this time of writing ElasticSearch 2.X, 5.X, 6.X
isn't yet supported (due to changes in the REST API and handling of facets). Follow the steps below to add
ElasticSearch 1.7 on your server:

Run the following command to import the Elasticsearch public GPG key into rpm:

    # rpm --import http://packages.elastic.co/GPG-KEY-elasticsearch

Create a new yum repository for ElasticSearch:

    # cat > /etc/yum.repos.d/elasticsearch-1.7.repo <<EOF
    [elasticsearch-1.7]
    name=Elasticsearch repository for 1.7.x packages
    baseurl=http://packages.elastic.co/elasticsearch/1.7/centos
    gpgcheck=1
    gpgkey=http://packages.elastic.co/GPG-KEY-elasticsearch
    enabled=1
    EOF

And install the package:

    # yum -y install elasticsearch

Add the ICU sorting and collations plugin:

    # /usr/share/elasticsearch/bin/plugin install elasticsearch/elasticsearch-analysis-icu/2.7.0

Make sure the ElasticSearch service starts at boot time and is up and running:

    # /bin/systemctl daemon-reload
    # /bin/systemctl enable elasticsearch.service
    # /bin/systemctl start elasticsearch.service

### MySQL

Install the MySQL database and set an administrative password:

    # /bin/systemctl daemon-reload
    # /bin/systemctl enable mariadb
    # /bin/systemctl start mariadb
    # mysql_secure_installation

Reset the 'root' password for MariaDB. Don't remove the 'anonymous' user. Disallow remote 'root' login. Don't remove the 'test' database. Reload the privileges table.

It is important to tune the MySQL database for librecat applications. Here are some recommended settings for MySQL that need to be added to the `[mysqld]` section of the `/etc/my.cnf` file:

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

Start the Gearman daemon and make sure it is running at boot time:

    # systemctl enable gearmand
    # systemctl start gearmand

### Perl

The LibreCat systems assumes a recent version of Perl installed on the system (version 5.10 or better). The development
team in Bielefeld and Ghent use the [plenv](https://github.com/tokuhirom/plenv) Perl binary manager to install a very
recent versions of Perl (version 5.20 or better). Follow the steps below to install plenv:

Checkout and install plenv **not as root** but with a normal Unix account that will run the Librecat server:

    $ git clone https://github.com/tokuhirom/plenv.git ~/.plenv
    $ echo 'export PATH="$HOME/.plenv/bin:$PATH"' >> ~/.bash_profile
    $ echo 'eval "$(plenv init -)"' >> ~/.bash_profile
    $ exec $SHELL -l
    $ git clone https://github.com/tokuhirom/Perl-Build.git ~/.plenv/plugins/perl-build/

Now a recent version of Perl can be installed and compiled (with thread support):

    $ plenv install -j 9 -D usethreads 5.24.3

LibreCat has many CPAN dependencies, they can be easiest installed using 'cpanm' and 'Carton' using the following commands:

    $ plenv global 5.24.3
    $ plenv install-cpanm
    $ cpanm Carton LWP::Protocol::https 
    $ plenv rehash

### Download and Compile

Download the latest version from https://github.com/LibreCat/LibreCat/releases or get the latest version via Git:

    $ git clone https://github.com/LibreCat/LibreCat.git

In the 'librecat' directory the 'carton' command can now be executed to download all CPAN dependencies as listed in the 'cpanfile':

    $ cd ${HOME}/LibreCat
    $ ls -ld cpanfile
    $ carton

### Bash Profile

Add your '.bash_profile' and add the following lines to be able to execute the LibreCat command line tools:

    $ vi ~/.bash_profile

    export LIBRECATHOME=${HOME}/LibreCat
    export PATH=${LIBRECATHOME}/local/bin:${PATH}
    export PERL5LIB=${LIBRECATHOME}/local/lib/perl5:${LIBRECATHOME}/lib

And reload your profile:

    $ source ~/.bash_profile

### Create tables, indexes an forms

LibreCat needs some MySQL tables to store the publications. Create these tables with the Mysql 'root' password created above:

    $ mysql -u root -p < devel/mysql.sql
    $ mysql -u root -p librecat_main < devel/librecat_main.sql

Initialise the ElasticSearch index 

    $ ./index.sh init

A basic setup of the database and ElasticSearch index with the provided sample data can be created with the following command:

    $ ./index.sh demo

Note that this command will first delete all existing indices and then create an index named "librecat1" and an alias named "librecat" pointing to this index.

All web forms are generated from the configuration file catmandu.forms.yml using the `generate forms` command:

    $ bin/librecat generate forms

The department tree on the homepage is generated from the departments database (if available) using the `generate departments` command:

    $ bin/librecat generate departments

### Start LibreCat

To start the LibreCat application a local configuration file needs to be available:

    $ cp config/catmandu.local.yml-example config/catmandu.local.yml

Start the development server with the 'boot.sh' script:

    $ ./boot.sh

The application is now available at http://localhost:5001. Login with username 'einstein' and password 'einstein'.

### After installation

#### Change the password for the built in admin user

On the command line generate a new hashed password using the `bmkpasswd` tool:

```
$ bmkpasswd YOUR_PASSWORD
```

where `YOUR_PASSWORD` is your secret new password for the `einstein` user. Fill add this password to the
`store.builtin_users.options.init_data.0.password` field in `config/catmandu.local.yml` and restart the
LibreCat server.

### Extra features (optional)

#### MathJax

To support MathJax in the LibreCat record input a [MathJax](https://www.mathjax.org/) JS distribution needs to be installed in your LibreCat environment:

    $ wget https://github.com/mathjax/MathJax/archive/v2.6-latest.zip
    $ cd public/javascripts
    $ unzip ../../v2.6-latest.zip
    $ mv MathJax-2.6-latest MathJax

See [[MathJax]] for more information.

#### Markdown (deprecated)

WARNING: This is a deprecated feature. We strongly advice against using Markdown in metadata records.

To support Markdown in the LibreCat record input a [Commonmark](http://commonmark.org/) JS distribution needs to be installed in your LibreCat environment:

    $ mkdir -p public/javascripts/commonmarkjs/dist/
    $ cd public/javascripts/commonmarkjs/dist/
    $ wget --no-check-certificate https://raw.githubusercontent.com/jgm/commonmark.js/master/dist/commonmark.min.js

See and read [[Markdown]] first before installing this library.

#### Integration of Markdown and MathJax
Just downloading Markdown and MathJax dependencies doesn't work. You will also need to reference the libraries in the front end code. The prefered way is to reference both in the file `views/footer.tt` (before the closing `</body>` tag) like this:
```html

<!-- Markdown support -->
<script src="/javascripts/commonmarkjs/dist/commonmark.min.js"></script>
<script>
var reader = new commonmark.Parser();
var writer = new commonmark.HtmlRenderer();
$(document).ready(function () {
    $('.cmark').each(function () {
    var text = $(this).html();
    parsed = reader.parse(text);
    var result = writer.render(parsed); // result is a String
    var r = result.replace(/<p>(.*?)<\/p>/g,"$1");
    $(this).html("");
    $(this).html(r);
  });
});
</script>

<!-- MathJax support -->
<script type="text/x-mathjax-config">
  MathJax.Hub.Config({
    tex2jax: {inlineMath: [['$','$'], ['\\(','\\)']]}
  });
</script>
<script async src="/javascripts/MathJax/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>
```

#### CSL
To support the CSL citation style processing a Docker image with the CSL software needs to be installed.

Install docker:

    # yum update -y
    # yum -y install docker-io
    # service docker start
    # chkconfig docker on

Clone the CSL repository and build a new docker image:

    # cd /opt
    # git clone --recursive https://github.com/LibreCat/citeproc-node
    # cd citeproc-node
    # docker build -t myciteproc .

Start the CSL docker image:

    # docker run -d -p 8085:8085 -t myciteproc

Or, start it automatically at boot time:

    # docker run --restart=always -d -p 8085:8085 -t myciteproc

Test if the CSL processor is running:

    # cd /opt/citeproc-node
    # curl --header "Content-type: application/json" \
           --data @sampledata.json -X POST \
           'http://127.0.0.1:8085?responseformat=html&style=modern-language-association'

See [[Citation Style Language]] for more information.