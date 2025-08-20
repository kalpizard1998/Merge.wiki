# Crear entorno virtual 

```

pip install virtualenv


 python -m venv venv

.\venv\Scripts\activate

```

### Instalar dependencias
``(venv) PS C:\Users\kevin\Desktop\Merge-colaborador>``


Instalar django
```
pip install django

django-admin startproject django_crud_api .



```



```
 python manage.py runserver 

```

# Instalacion modulo django rest framework

Estando en el entorno virutal 


```
pip install djangorestframework

```

### Instalacion para poder comunicar frontend con backend 

Añade headers
```

pip install django-cors-headers 
```

Configuracion añadiendo corsheaders y rest_framework en ``Merge-colaborador\django_crud_api\settings.py``

``INSTALLED_APPS``



```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'corsheaders',  # Añadido
    'rest_framework', #
    'task', # Agregar la aplicacion
    
]


```
``MIDDLEWARE``
```
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    # Cors
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

```

configuracion de permiso de conexióm
Al final del archivo 
```
# Cors authorization 
CORS_ALLOWED_ORIGINS = []
```

Ejecutar servidor 
```
 http://127.0.0.1:8000/  
```







# Instalar una aplicacion tareas 
```
 python manage.py startapp tareas
```


Para añadir la aplicacion a nuestro proyecto 
```

python manage.py startapp tasks


```

Para ejecutar modelos de la base de datos 

```
python manage.py migrate 


```

# Modelo de tareas

``\Merge-colaborador\task\models.py``
Crear clase de python para crear la tabla task 



```
from django.db import models

# Create your models here.
class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    done = models.BooleanField(default=False)

    def __str__(self):
        return self.title

```

Crear tabla 

```
python manage.py makemigrations tasks
```
Corre unicamente migraciones de tareas 

``C:\Users\kevin\Desktop\Merge-colaborador\tasks\migrations\0001_initial.py``


Para confimar la migracion
```
python manage.py migrate tasks      
```

```
python manage.py runserver  
```

# Super usuario 
```
python manage.py createsuperuser

```

Completar credenciales ``Guardarla``
```
http://localhost:8000/admin/
```


Visitar django administration ``Usar credenciales``


``Merge-colaborador\tasks\admin.py``



```


from django.contrib import admin
from .models import Task  # ← Importa desde tus modelos locales

admin.site.register(Task)
```





























































