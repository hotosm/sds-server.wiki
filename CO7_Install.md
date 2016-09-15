My notes from a CentOS 7.2 (x86_64) installation. Might help someone. `SELinux` is `enabled` on the system, but there is some other crazy installation instructions in here. Also, everything is done as `root`-user in the system. I followed the installation guide [here](https://osm-tw.gitbooks.io/learnosm-tw/content/sys_admin/draft0800-12-25-sds.html) and *converted* the installation from Ubuntu to CentOS. Please feel free to update the documentation.

* Author: Jonas Björk <jonas.bjork@gmail.com>
* Date: 2016-09-15

# Install CentOS and upgrade the operating system

I started with installation from CentOS Minimal ISO downloaded at [centos.org](https://www.centos.org/download/). Then I added the [EPEL](https://fedoraproject.org/wiki/EPEL)-repo and `yum-utils`, and finally upgraded the system:

    # yum -y install epel-release yum-utils
    # yum-config-manager --enable epel
    # yum -y upgrade

# Install PostgreSQL 9.5

Next step was to install the PostgreSQL 9.5 database-server:

    # rpm -ivh https://download.postgresql.org/pub/repos/yum/9.5/redhat/rhel-7-x86_64/pgdg-centos95-9.5-2.noarch.rpm
    # yum group install "PostgreSQL Database Server 9.5 PGDG"

No configuration needed yet. Just leave as is.

# Install dependencies

According to the guide I followed at [osm-tw.gitbooks.io](https://osm-tw.gitbooks.io/learnosm-tw/content/sys_admin/draft0800-12-25-sds.html) I need to install some dependencies:

    # yum -y install curl git-core gcc gcc-c++ make openssl-devel bison openssl readline readline-devel
    # yum -y install zlib zlib-devel openssl-devel libyaml-devel sqlite sqlite-devel libxml2-devel
    # yum -y install libxslt-devel autoconf glibc-devel libcurl-devel libpqxx-devel

# Install NodeJS

We also need to install [NodeJS](https://nodejs.org/en/) so we add the repo and install it:

    # rpm -Uvh https://rpm.nodesource.com/pub_4.x/el/7/x86_64/nodesource-release-el7-1.noarch.rpm
    # yum -y install nodejs
    # node --version
    v4.5.0

# Configure PostgreSQL

Then we initialize the PostgreSQL database and configure the `pg_hba.conf` file as specified in the guide:

    # /usr/pgsql-9.5/bin/postgresql95-setup initdb

Open `pg_hba.conf` file for editing:

    # vi /var/lib/pgsql/9.5/data/pg_hba.conf

And change this:

    # "local" is for Unix domain socket connections only
    local   all             all                                     peer
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            ident
    # IPv6 local connections:
    host    all             all             ::1/128                 ident

To this:

    # "local" is for Unix domain socket connections only
    local   all             all                                     trust
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            trust
    # IPv6 local connections:
    host    all             all             ::1/128                 trust

*It's the peer and ident words that we are changing to trust.*

Now it's time to enable and start PostgreSQL:

    # systemctl enable postgresql-9.5
    Created symlink from /etc/systemd/system/multi-user.target.wants/postgresql-9.5.service
      to /usr/lib/systemd/system/postgresql-9.5.service.
    # systemctl start postgresql-9.5

# Install RVM and Ruby

Now we install [rvm](https://rvm.io) and [Ruby](https://www.ruby-lang.org/en/):

    # curl -sSL https://rvm.io/mpapis.asc | gpg2 --import -
    # curl -L get.rvm.io | bash -s stable

Add user root to the rvm group:

    # usermod -a -G rvm root
    # source /etc/profile.d/rvm.sh
    # rvm install 2.3
    # gem install rdoc-data && rdoc-data --install

# Install Passenger and Apache

Reference URLS: [yum_repo](https://www.phusionpassenger.com/library/install/apache/yum_repo/) and [install guide](https://www.phusionpassenger.com/library/install/apache/install/oss/el7/).

    # yum -y install httpd apr-devel apr-util-devel pygpgme curl
    # curl --fail -sSLo /etc/yum.repos.d/passenger.repo https://oss-binaries.phusionpassenger.com/yum/definitions/el-passenger.repo
    # yum -y install mod_passenger
    # systemctl restart httpd

Validate the Passenger installation:

    # /usr/bin/passenger-config validate-install

# Install SDS

First we create the user `hot_josm` in the database:

    # su postgres -c "createuser hot\_josm"

Then we set permission:

    # su postgres
    bash-4.2$ psql
    psql (9.5.4)
    Type "help" for help.
    
    postgres=# ALTER USER hot_josm CREATEDB;
    postgres=# \q

And download and install SDS-server:

    # cd /var/www/
    # curl -L -O https://github.com/hotosm/sds-server/tarball/master
    # tar -zxvf master
    # cd hotosm-sds-server-9e03e51/
    # rm Gemfile.lock
    # gem install bundle
    # gem install nokogiri -- --with-pg-config=/usr/pgsql-9.5/bin/pg_config
    # bundle config build.pg --with-pg-config=/usr/pgsql-9.5/bin/pg_config
    # bundle config build.nokogiri --with-pg-config=/usr/pgsql-9.5/bin/pg_config
    # bundle install
    # bundle exec rake db:create RAILS_ENV=production
    # bundle exec rake db:migrate RAILS_ENV=production

Create a admin user in the database:

    # rake db:create_admin[firstname,surname,email@domain.tld,yourPassword] RAILS_ENV=production

> Change firstname, surname, email@domain.tld and yourPassword to your own values.

Test the application (still in the hotosm-sds-server-9e03e51 folder):

    # rails server -e production

# Configure Passenger

We need to change the ruby binary path in `passenger.conf` so it uses our rvm installed ruby version:

    # vi /etc/httpd/conf.d/passenger.conf

    #PassengerRuby /usr/bin/ruby
    PassengerRuby /usr/local/rvm/wrappers/ruby-2.3.0/ruby

And then we create a vhost file for the application in Apache:

    # vi /etc/httpd/conf.d/sds.conf

    <VirtualHost *:80>
      ServerName 192.168.1.100 # Your IP here
      DocumentRoot /var/www/hotosm-sds-server-9e03e51/public
    
      <Directory /var/www/hotosm-sds-server-9e03e51/public>
        AllowOverride all
        Options -MultiViews
      </Directory>
    </VirtualHost>

Restart Apache:

    # systemctl restart httpd

Now you can access the application on http://192.168.1.100/ (your IP here).


# Reference

* [Installation Guide](https://osm-tw.gitbooks.io/learnosm-tw/content/sys_admin/draft0800-12-25-sds.html)
* [Github Repo](https://github.com/hotosm/sds-server)
* [hotosm.org/projects](https://hotosm.org/projects)










