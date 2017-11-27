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
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/cs_cz.affix /usr/share/postgresql/9.6/tsearch_data/
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/cs_cz.dict /usr/share/postgresql/9.6/tsearch_data/
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/en_us.dict /usr/share/postgresql/9.6/tsearch_data/
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/en_us.affix /usr/share/postgresql/9.6/tsearch_data/
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/czech.stop /usr/share/postgresql/9.6/tsearch_data/
sudo wget https://raw.githubusercontent.com/UPOLSearch/UPOL-Search-Engine/development/psql_dicts/english.stop /usr/share/postgresql/9.6/tsearch_data/
```

```
sudo su postgres
createdb upol
createuser upol
```

# MongoDB setup
```
mongo
```
Then enter
```
db.createUser( { user: "upol",
                 pwd: "passwd",
                 roles: ["readWrite"] })
```

# Apache setup
```
cd /var/www/
sudo mkdir UPOL-Search-Engine
cd UPOL-Search-Engine/
sudo nano upol-search-engine.wsgi
```
paste
```
#!/usr/bin/python
activate_this = '/home/upol-search-engine/upol-search-engine/bin/activate_this.py'
with open(activate_this) as file_:
    exec(file_.read(), dict(__file__=activate_this))

import sys
import logging
logging.basicConfig(stream=sys.stderr)

from upol_search_engine.upol_search_engine import app as application
application.secret_key = 'SECRET_KEY'
```
