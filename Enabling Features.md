# Enabling Features

This document talks about enabling features within Kibana and the Security stack.  In order to use all the features (mostly dashboards and reports) within Kibana SIEM you may have to modify your index mappings.

### Create & Modify Index Mappings

As an example you can use the provided Python script to create a new (or modify an existing) elasticsearch index and modify its mappings to support features/UI components within the Elastic Kibana SIEM feature set.  Access this script here:

* [Modify Elasticsearch Index Field Mappings](https://github.com/swimlane/elk-tls-docker/blob/master/bin/modify_index_mappings.py)

### Create New Superuser

As an example you can use the provided Python script to create a new `superuser` within all services of `elk-tls-docker`. Access the script here to create a new `superuser` account:

* [Create New Superuser](https://github.com/swimlane/elk-tls-docker/blob/master/bin/create_new_superuser.py)

### Loading pre-packaged rules

To access or load elastic's pre-packaged signals (detection rules) you can run the following after creating the default space above. This script can be found here: 

* [Load Pre-Packaged Kibana SIEM Detection Rules](https://github.com/swimlane/elk-tls-docker/blob/master/bin/load_pre_packaged_detection_rules.py)

## Adding Data to Kibana

Now we need to add some data.  You can do this the traditional way by just configuring all your systems to point to Logstash or Elasticsearch or Kibana or you can use a few shortcuts :)

I am providing two different shortcuts.  The first is using a project I wrote called `soc-faker` and the other is sending data directly to the `filebeat` service. You can find them both below:

* [Generate Fake Elasticsearch Documents using soc-faker](https://github.com/swimlane/elk-tls-docker/blob/master/bin/send_document_to_elasticsearch.py)
* [Send raw strings to filebeat using sockets](https://github.com/swimlane/elk-tls-docker/blob/master/bin/send_data_to_filebeat.py)