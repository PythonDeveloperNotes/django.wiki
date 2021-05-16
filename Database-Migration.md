### Basic Command
```
python3 manage.py showmigrations
python3 manage.py makemigrations
python3 manage.py makemigrations App_Books
python3 manage.py migrate
```

### Create Super User
```
python3 manage.py createsuperuser
```

### Reverse Migration
```
python3 manage.py migrate App_Books 0002 (reverse)
python3 manage.py migrate App_Books zero (reverse all)
```

### Reset Migration
```
pip3 install django-reset-migrations
python3 manage.py migrate --fake-initial
python3 manage.py migrate --fake
python3 manage.py migrate --fake App_Books zero
```

## Error: django.db.migrations.exceptions.InconsistentMigrationHistory
1. delete all migration 000x.py
1. Delete Sqlite
1. Delete current database in MySql (drop database zhamri_db)
```
$ python3 manage.py makemigrations
$ python3 manage.py migrate
$ python3 manage.py createsuperuser
```

## References
1. https://simpleisbetterthancomplex.com/tutorial/2016/07/26/how-to-reset-migrations.html
1. https://docs.djangoproject.com/en/3.2/topics/migrations/
1. https://pypi.org/project/django-reset-migrations/
