# Installing a new database image onto a working postgres development setup
```
bundle exec rake db:drop db:create && psql contradev < ~/contradb-2017-03-30.sql
```

# Configuring Ubuntu 14.04-16.04 for the first time

```
sudo apt-get install postgresql
bundle install
bin/rake db:setup
```
That last command fails - don't panic - it's time to talk directly to postgres and setup a user!
```
sudo su - postgres -c psql
```

have a conversation about like this with psql (note that my username is `dm` - you'll want to sub your own username, or even specify something such as contrajane in `config/database.yml`) ...
```
postgres=# CREATE USER dm;
CREATE ROLE
postgres=# ALTER USER dm superuser;
ALTER ROLE
postgres=# \password dm
Enter new password: balance+swing
Enter it again: balance+swing
```
**Control-d** out of psql to drop back to the shell. 

Then, for the win, this again:

```
bin/rake db:setup
```