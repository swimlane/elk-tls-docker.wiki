# Environment Details

Below is a map of common services and their IPs/Ports created by this docker-compose project:

|Service      |Protocol    | IP Address | Port(s)   |
|-------------|------------|------------|-----------|
|Elasticsearch|https       |0.0.0.0     |9200, 9300 |
|Logstash     |udp         |0.0.0.0     |12201, 5000|
|Logstash     |tcp         |0.0.0.0     |5000       |
|Logstash     |http        |0.0.0.0     |5044,5045,9600 |
|Kibana       |https       |0.0.0.0     |5601       |
|Packetbeat   |http        |0.0.0.0     |Will capture local traffic|
|Filebeat     |tcp         |0.0.0.0     |9000       |
|Metricbeat   |tcp         | N/A        | N/A       |
|Elastic Agent|tcp         |0.0.0.0     |22         |

