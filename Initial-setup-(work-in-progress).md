Create users
```
useradd celery
adduser upol-search-engine
```

Create venv and download project
```
su upol-search-engine
cd
virtualenv -p $(which python3.6) venv
source venv/bin/activate
pip install -I git+https://github.com/UPOLSearch/UPOL-Search-Engine
```

Create config file
as root
```
mkdir /etc/upol_search_engine/
nano /etc/upol_search_engine/config.ini
```
```
[Settings]
mongo_db_server = localhost
mongo_db_port = 27017
mongo_db_user = xxxx
mongo_db_password = xxxx

postgresql_db_server = localhost
postgresql_db_port = 5432
postgresql_db_name = upol
postgresql_db_user = xxxx
postgresql_db_password = xxxx
postgresql_table_name = index

log_dir = /var/log/upol_search_engine/
crawl_task_frequency = 1/s
crawl_every_n_days = 4

analytics_id = xxxxxxxxxxxx
```

# PostgreSQL setup
Copy lang dicts
```
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/cs_cz.affix /usr/sh
are/postgresql/9.6/tsearch_data/
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/cs_cz.dict /usr/sh
are/postgresql/9.6/tsearch_data/
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/en_us.dict /usr/sh
are/postgresql/9.6/tsearch_data/
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/en_us.affix /usr/sh
are/postgresql/9.6/tsearch_data/
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/czech.stop /usr/sh
are/postgresql/9.6/tsearch_data/
wget https://raw.githubuse
rcontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/english.stop /usr/sh
are/postgresql/9.6/tsearch_data/
```