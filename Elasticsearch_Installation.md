## Elasticsearch Installation
* Download https://www.elastic.co/downloads/past-releases/elasticsearch-5-6-9
* Install Java JDK 8+ and make sure that %JAVA_HOME% is set in your path.
* Unzip elasticsearch-5.6.9 to your preferred location. In this tutorial, we unzip it to C:\elasticsearch on a windows machine.
* Edit elasticsearch.yml and set path.repo to your snapshot repo. For example,
```
path.repo: C:/elasticsearch/elasticsearch_backup
```

