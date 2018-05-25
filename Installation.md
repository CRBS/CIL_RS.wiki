### Clone the repo
git clone https://github.com/slash-segmentation/CIL_RS.git

mv CIL_RS/CIL_RS /var/www/html


### Create a configuration JSON file
* Create a file called cil_service_config.json under /var/www or anywhere else outside of Apache root directory. 
* Make sure that Apache has the permission to access cil_service_config.json
* Your cil_service_config.json should look like the following:
```
{
  "cil_service_users":[
  	{
  	   "username":"cil",
  	   "key":"YOUR_KEY_STRING"
  	}
  ],
  "cil_pgsql_db":"host=YOUR_HOST port=5432 dbname=YOUR_DB_NAME user=YOUR_USER_NAME password=YOUR_PWD",
  "cil_unit_tester":"cil:YOUR_KEY_STRING",
  "elasticsearch_host_stage":"http://YOUR_STAGING_ELASTICSEARCH_HOST:9200",
  "elasticsearch_host_prod":"http://YOUR_PRODUCTION_ELASTICSEARCH_HOST:9200"
}
```

### Edit config.php
* Edit application/config/config.php 
```
$cil_config_file = "/var/www/cil_service_config.json"; //Or your own path
```
