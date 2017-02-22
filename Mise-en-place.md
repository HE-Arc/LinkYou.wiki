
# Setup database

Créer un utilisateur et une base de données postgre

```
>> sudo su - postgres
>> psql

>> CREATE DATABASE linkyou;
>> CREATE USER myprojectuser WITH PASSWORD 'password';

>> ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
>> ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
>> ALTER ROLE myprojectuser SET timezone TO 'UTC';

>> GRANT ALL PRIVILEGES ON DATABASE linkyou TO myprojectuser;
```

Configurer les variables d'environnement

```
# ~/.bashrc

export LINKYOU_DEBUG=True
export LINKYOU_DB_NAME="snapventure"
export LINKYOU_DB_USER="root"
export LINKYOU_DB_PASSWORD="1234"
export LINKYOU_DB_HOST="localhost"

```