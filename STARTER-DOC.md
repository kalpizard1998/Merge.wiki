# No tengo permiso para hacer push 
```
ssh-keygen -t ed25519 -C "kevinalpizar1998@gmail.com"

```

Enter, Enter, Enter para usarla por defecto 


The key fingerprint is:
```
SHA256:XLK/Ju0PqYO7dOAzUpqX8wcQg5ITvwTv3z5vz5EL6cQ kevinalpizar1998@gmail.com
```
Ir a GitHub a agregarla en el ssh key 

[Link para agregar SHH key](https://github.com/settings/ssh/new)

### Paso 2: Probar la conexión SSH
```
ssh -T git@github.com

```

Deberías ver:
```
Hi KevinAlpizarDev! You've successfully authenticated, but GitHub does not provide shell access.
```


### Paso 3: Cambiar a SSH y hacer push
```

# Cambiar de HTTPS a SSH
git remote set-url origin git@github.com:kalpizard1998/merge.git

# Hacer push
git push -u origin main
```

## Si aún sale error 403 (sin permisos):

```
# Cambiar a TU repositorio (necesitas hacer fork)
git remote set-url origin git@github.com:KevinAlpizarDev/merge.git

# Hacer push a tu propio repositorio
git push -u origin main

```






