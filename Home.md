# Instrucciones de despliegue de la aplicación

### Base de datos

El proyecto se ha realizado usando una base de datos de PostgreSQL. Para configurarla, debemos modificar los parámetros del fichero settings.py, en particular la variable DATABASES['default']. En esta, podemos configurar el usuario de la base de datos, en qué direccion se encuentra la misma, y el nombre de la base de datos. En caso de querer usar SQLITE, podemos activarlo mediante export SQLITE=1, y desactivarla mediante unset SQLITE

### Despliegue de la aplicación de forma local

En primer lugar, necesitamos instalar los paquetes que encontramos dentro del fichero requirements.txt. Para ello, ejecutamos _pip3 install -r requirements.txt_

A continuación, aplicamos los modelos en la base de datos:
 - _python3 manage.py migrate_
 - _python3 manage.py migrate --run-syncdb_
 - _python3 manage.py makemigrations_
	
Antes de desplegar, debemos preparar los ficheros estáticos (css, js, imágenes, música). Para ello, ejecutamos _python3 manage.py collectstatic_

La aplicación se encuentra lista para el despliegue, mediante _python3 manage.py runserver_


### Despliegue de la aplicación en heroku

Para desplegar la aplicación en heroku, debemos seguir los siguientes comandos

1) _heroku login_ (iniciar sesión en nuestra cuenta de heroku)
2) _heroku create <nombre_app>_ (creamos la aplicación con el nombre que queramos)
3) _git push heroku master_ (subimos aplicación a heroku)
4) _heroku ps:scale web=1_
5) _heroku run bash_ (accedemos a la terminal donde se ha desplegado la aplicación)
6) _python3 manage.py migrate_ (para crear las tablas necesarias de la bbdd)
7) _python3 manage.py migrate --run-syncdb_
8) _python3 manage.py makemigrations_
9) _python3 manage.py createsuperuser_ (crear un superusuario para las gestiones de administrador)


### Tests para probar la aplicación

Se ha creado una bateria de tests para comprobar el correcto funcionamiento de la aplicación. Para ejecutarlos, podemos usar los siguientes comandos: 

 - _python3 manage.py test tests_additional_P4_
 - _python3 manage.py test logic.tests_services_P4_
 - _python3 manage.py test logic.tests_function_
 - _python3 manage.py test datamodel.tests_models_