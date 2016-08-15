NB: This is to prevent migration clashes

If you created a new migration file while working with django models, just before you merge to staging:

1) Roll back to the previous migration before yours (the last migration file you had from staging)
```
python manage.py migrate <app_name> <previous_migration_file_number>
```
or if your migration file is the first (0001)
```
python manage.py migrate <app> zero
```

2) Delete the migration file you created

3) `pull --rebase` with staging so that you have any newly created migration already in staging that had been created for the app you are working with

4) Recreate your migration file
```
python manage.py makemigrations
```

5) Merge successfully to staging