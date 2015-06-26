#direct use develop branch empty_db
1. git merge develop
2. git checkout develop -- data/sql/empty_db.sql
3. mysql -uroot -ppassword -dcruise < data/sql/empty_db.sql
4. git rm {new migrate files in this hotfix}
5. python manage.py makemigrations
6. {select yes to create test db}

#if you want test data in cruise db
1. python manage.py rebuild_index
2. python manage.py devdata --action push --populate --settings=cruise2.settings.dev