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


python manage.py runserver


```

# Instalar una aplicacion tareas 
```
 python manage.py startapp tareas
```


Para añadir la aplicacion a nuestro proyecto 
```

python manage.py startapp task


```

Para ejecutar modelos de la base de datos 

```
python manage.py migrate 


```





```
 python manage.py runserver 

```

### Instalacion modulo django rest framework

Estando en el entorno virutal 


```
pip install djangorestframework

```

### Instalacion para poder comunicar frontend con backend 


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































































