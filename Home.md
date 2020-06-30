Welcome to the selfpower.ro wiki!

## Create postgresql for django
- pentru local cream un DB de test (nu conteaza parola, caci nu suntem in productie
- proiectul merge si cu sqlite
- insa daca vrem sa folosim postgres cand rulam prima data:
- db name si pass trebuie sa corespunda (sa fie adaugate) in settings
```sql
CREATE USER "selfpowerdbuser" WITH PASSWORD 'password';

ALTER ROLE "selfpowerdbuser" SET client_encoding TO 'utf8';
ALTER ROLE "selfpowerdbuser" SET default_transaction_isolation TO 'read committed';
ALTER ROLE "selfpowerdbuser" SET timezone TO 'Europe/Bucharest';

GRANT ALL PRIVILEGES ON DATABASE "selfpowerdb" TO "selfpowerdbuser";
```

Nota: Daca este un DB creat de la zero, trebuie sa rulam si `python manage.py createsuperuser` ca sa ne putem loga in django-admin.