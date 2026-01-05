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