1. activate your django virtual environment
2. navigate your project directory (not necessary)
3. install ipython via pip 
```
pip install ipython
```
4. install django extension via pip
```
pip install django-extensions
```
5. add this in settings.py
```
INSTALLED_APPS = (
  ...
  'django_extensions'
  ...
```
6. run this command 
```
python manage.py shell_plus
```

this command open the django interactive Ipython shell 
