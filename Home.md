Welcome to the eventyay wiki!


# Initial list of findings

If you fiddled with the Admin mode button too many times and want to reset the setup:

Enter the PostgreSQL Docker:
```bash
$ psql eventyay-db
```
Then run this code:
```sql
 TRUNCATE base_staffsessionauditlog, base_staffsession RESTART IDENTITY;
```
This will clear all the logs and restart the ID from 1. This will also log out the existing session.

It is vital to run Celery otherwise, the ticketing system will not work:
```sh
$ . .venv/bin/activate
(eventyay-unified) $ celery -A eventyay worker -l info
```

To force rebuild the static CSS files:
```sh
(eventyay-unified) $ python manage.py collectstatic --noinput
(eventyay-unified) $ python manage.py compress --force
```

To fast-forward the branch before pushing:
```sh
git pull --rebase origin <branch>
```

To build the video component:

Go to `/eventyay/app/eventyay/webapp/video` and then run

```sh
OUT_DIR=../../static.dist npm run build
```