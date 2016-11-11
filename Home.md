# Importar Base de datos existente con Django
## Importar datos desde SQL
### Crear base de datos
1. sudo -i -u postgres
2.  psql
3.  create database base_transito with owner=postgres;
4.  \q
5.  exit

### Descargar SQL e ingresar al directorio en donde se encuentra

*cd Descargas*
### Crear tablas e importar datos

*psql -U postgres -W -h localhost base_transito < base-respaldo.sql*

### Ingresar a la base de datos

*psql -h localhost -U postgres base_transito*

*\d --> Mostrar tablas*

## Crear clases a partir de la base de datos existente

### Crear un proyecto
*mkdir proyecto*
*cd proyecto*

### Crear un virtualizador
*virtualenv env*
### Activar el virtualizador
*source env/bin/activate*

### Activar el virtualizador
- pip install psycopg2
- pip install django==1.8

### Iniciar un proyecto en Django
*django-admin.py startproject transito_ec*

### Configurar base de datos en el archivo settings.py
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'base_transito',
        'USER':'postgres',
        'PASSWORD':'utpl',
        'HOST':'127.0.0.1',
        'PORT':'5432',
    }
}
```
### Inspeccionar base de datos y exportar resultados
*python manage.py inspectdb > mimodelo.py*
### Crear app autos
*Agregar salida mimodelo.py al models.py de la aplicación*

### Agregar la app en el settings.py
```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'autos',
)
```
### Crear migraciones para los modelos de la aplicación autos
*python manage.py makemigrations autos*

### Aplicar los cambios detectados con makemigrations
*python manage.py migrate*

### Crear superusuario
*python manage.py createsuperuser*

### Agregar las clases al admin.py

```python
from django.contrib import admin

# Register your models here.

from autos.models import *

admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)
```