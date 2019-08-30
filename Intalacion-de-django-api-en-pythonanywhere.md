1) Crear un bash nuevo lo cual abrirá una consola
2) Dentro de la consola debo ver donde estoy posicionado con el comando
$ pwd
output: /home/ricardosikic

3) Pasamos a clonar el repositorio que contiene la api dentro de la consola.
$ git clone .....

4) Luego del paso 3 completo procedo a instalar virtualenv para esta consola y poner el nombre del enviroment en este caso "my env".
$ mkvirtualenv --python=/usr/bin/python3.7 myenv

5) Procedo mediante pip a instalar django en la consola como tambien djangorest
$ pip install django

6) Una vez completado abro una nueva ventana y voy a "web" dentro del sitio para poder crear una nueva web app dale click, y luego add a new webapp. se abrirá una pantalla y le darás a configuración manual en ella debes elegir la versión de python luego next y ya podrás ver la aplicación creada.

7) luego dentro de esa misma ventana, ve hasta virtualenv y colocas el nombre de el virtual env que creaste en bash

8) Pasas a WSGI configuration file, luego das click /var/www/ricardosikic_pythonanywhere_com_wsgi.py y borra todo lo que no es django como tambien virtualenv y custom wsgi que son comentarios. Ademas del hello world example.

9) Durante este proceso ve a django comentarios y descomenta todo lo que tenga un # 

10) Me voy al bash y coloco el comando ls para ver el nombre de mi proyecto que en este caso me apareceran los readme y el nombre "api-django-test"

11) Luego entro a mi proyecto mediante cd:
$cd api-django-test
después de eso ya me debería aparecer que estoy dentro del file y en master ahora si muestro el pwd(print working directory) me debera aparecer "/home/ricardosikic/api-django-test" y esa es la path que estoy interesado para ponerlo dentro del path del archivo del paso 8:

$pwd
output: /home/ricardosikic/api-django-test

12) Reemplazo ese path que me dio con pwd y lo coloco en el path del wsgi del paso 8:

desde: path = '/home/ricardosikic/mysite'
a: path = '/home/ricardosikic/api-django-test'

13) Debo actualizar el enviroment 
os.environ['DJANGO_SETTINGS_MODULE'] = 'mysite.settings'
con el nombre del proyecto que puse en django startproject tanto, que en este caso es back:

os.environ['DJANGO_SETTINGS_MODULE'] = 'back.settings'

14) Luego de eso puedo cerrar o guardar el file y regreso para dar al botón reload dentro de web. ahora si puedo abrir la dirección (luego del reload) cuando reinicie el sitio me aparecerá un error con los hosts por lo tanto debo copiar mi dirección de la app y colocarla en hosts: ['....com'] (esto en la pestaña files) luego de eso hago reload y me saldrá el sitio pero sin estilos.

15) Para solventar los archivos de estilo que no aparecen en la pagina me dirijo de nuevo a settings.py desde la pestaña files entro a mi proyecto y me dirijo a settings > al final del archivo coloco STATIC_ROOT = '/home/ricardosikic/api-django-test/static' y guardo

16) Luego regreso al bash de nuevo y veo que este en el directorio correcto y luego corro:
$ python manage.py collectstatic
luego coloco ls y me debera aparece static.

17) luego voy a web y en la pestaña url y coloco en "enter url": /static/ y el directory "enter path": /home/ricardosikic/api-django-test/static 

18) cuando el paso 17 este hecho le doy click a reload una vez mas  y me aparecera la api ya hecha.
