
# .env Settings

The `.env` file contains all environmental variables and should be the only thing you need to change or modify to use this project.  

> The default `.env` file is for a system with atleast 8GB of RAM available.  You may need to adjust the `HEAP` configuration variables based on your systems specs.  If you have only 4GB then cut these in half.

```text
ELK_VERSION=7.12.0
ELASTIC_USERNAME="elastic"
ELASTIC_PASSWORD="some_password"

# Configuration Variables
ELASTICSEARCH_HEAP="2g"
LOGSTASH_HEAP="1g"
PACKETBEAT_HEAP="256m"
FILEBEAT_HEAP="256m"
METRICBEAT_HEAP="256m"
XPACK_ENCRYPTION_KEY="somesuperlongstringlikethisoneMQBbtsynu4bV2uxLy"

# Self signed TLS certificates
CA_PASSWORD="some password"
CA_DAYS=3650
ELASTIC_DIR=/usr/share/elasticsearch
LOGSTASH_DIR=/usr/share/logstash
KIBANA_DIR=/usr/share/kibana
PACKETBEAT_DIR=/usr/share/packetbeat
FILEBEAT_DIR=/usr/share/filebeat
METRICBEAT_DIR=/usr/share/metricbeat

# Letsencrypt certificates
## Setting STAGING to true means it will generate self-signed certificates
## Setting STAGING to false means it will generate letsencrypt certificates
# STAGING=false
STAGING=true

# swag Configuration
#DOMAIN=mydomain.com
#SUBDOMAIN=kibana
#SUBFOLDER=kibana
#EMAIL=email@email.com
#TIMEZONE=America/Chicago
```

Below are details about what each variable means in the context of this project:

### ELK_VERSION

This is the version of Elastic that will be used with all containers. If you started to use `7.8.0` and then wanted to upgrade to `7.9.0` you can do so by specifying whatever version you want.  Once you have done this, then you can run `docker-compose build` and it will rebuild the containers using the prescribed version.  Next just run `docker-compose up -d` and wait until your services are back up and running.

### ELASTIC_USERNAME

This is the name of the `Elastic` user account that you have defined.  You can leave this as it's default, since `elastic` is a default account.

### ELASTIC_PASSWORD

The password you want to use for the `elastic` user.  By default this password will be used for all services, and this is completely fine for playing around and trying it out.  If you are planning on using this in production, then please see notes about [CERTIFICATES](Certificates).

### ELASTICSEARCH_HEAP

This is the amount of memory used by Elasticsearch to do it's job.  Keep this in mind when playing around.

### LOGSTASH_HEAP

This is the amount of memory used by Logstash to process and receive logs from your sources (e.g. packetbeat, filebeat, etc.).  So depending on the size of your logging whether in production or just playing around on your network, keep this in mind.  For a demo environment, 1GB is plenty but you can increase as needed.

### PACKETBEAT_HEAP

If using a single system (basically not capturing your entire network) then `256MB` is plenty of HEAP.  Adjust if you start to see issues with capturing of flow traffic.

### FILEBEAT_HEAP

This is definitely plently memory unless you are sending massive files using filebeat.  If so increase if needed.

### METRICBEAT_HEAP

This is definitely plently memory for metricbeat. 

### XPACK_ENCRYPTION_KEY

This encryption key is used to enable `Security` features within Kibana SIEM.  Set this to a long random value (e.g. a SHA256/SHA512 would work).

### CA_PASSWORD

This is the password that is used when generating your self-signed Certificate Authority.  

### CA_DN

The Domain name that generated this Certificate Authority certificate.  This should be left the default value but you can change it - I just haven't fully tested what happens :)

### CA_DAYS

This really doesn't matter, but it's the length that the certificate will expire.

### DIRECTORY VARIABLES

The additional variables are where certificates, configuration files, etc. will be copied to inside of each services container.  These can be changed but probably best to leave these as default.

### STAGING

The STAGING variable when set to `true` will generate self-signed certificates
Setting STAGING to `false` means it will generate letsencrypt certificates

### DOMAIN

This is the root domain in which you want to access `elk-tls-docker` from.

### SUBDOMAIN

This is the subdomain in which you want to access your Kibana instance.  Example is `https://kibana.domain.com`

### EMAIL

This is the email address in which any errors will be sent regarding LetsEncrypt and the swag container

### TIMEZONE

The timezone that is used by swag.
