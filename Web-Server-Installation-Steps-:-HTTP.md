## Warning
This is basic install without security layer

### Variables
Replace variables before running
* `<strong_password>` : sk_admin user password
* `<server_ip>` : ip addresss for server
* `<apache2_config>` : Sokikom config file text

### OS
Ubuntu 15.10 / Ubuntu 14.04 LTS

### Software
    apt-get -y -o Acquire::ForceIPv4=true update
    apt-get -y -o Acquire::ForceIPv4=true upgrade
    apt-get -y install vim
    apt-get -y install apache2
    apt-get -y install php5
    apt-get -y install php5-mysql
    apt-get -y install git-all
    apt-get -y update

### Create sk_admin user
    useradd -m -s /bin/bash sk_admin
    usermod -p $(echo <strong_password> | openssl passwd -1 -stdin) sk_admin
    usermod -a -G sudo sk_admin
    logout

### Login as sk_admin
    ssh sk_admin@<server_ip>

### Setup application directory
    mkdir public
    mkdir -p public/sokikom.com/{log,backup}
    sudo chmod a+rx ~
    sudo chmod -R a+rx ~/public

### Install Repo from URL
    mkdir {~/.git,repo}
    git config -l
    git clone https://github.com/sokikom/sokikom_php.git repo

### Link DocumentRoot to repo
    sudo ln -s /home/sk_admin/repo/public /home/sk_admin/public/sokikom.com

### Remove default Apache config
    sudo rm -rf /etc/apache2/sites-available/*
    sudo rm -rf /etc/apache2/sites-enabled/*

### Add sokikom.com.conf
    sudo vi /etc/apache2/sites-available/sokikom.com.conf

[`<apache2_config>`](https://github.com/jdbence/corporate-dashboard/wiki/Apache-HTTP-:-sokikom.com.conf)
> You can also use cat

### Setup apache config
    sudo a2ensite sokikom.com.conf
    sudo a2enmod rewrite
    sudo service apache2 restart