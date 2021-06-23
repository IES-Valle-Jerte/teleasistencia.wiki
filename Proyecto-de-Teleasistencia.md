La Wiki del proyecto se divide en aspectos funcionales a seguir para el desarrollador y en un manual de usuario

## Aspectos funcionales para el desarrollador

1. **Login**: El login de la aplicación se puede llevar a cado de dos maneras distintas, mediante usuario y contraseña (login normal) y mediante autentificación social con otras cuentas (por ahora solo se permite cuentas de Google). Para el primer tipo, las cuentas son las típicas de Django, se puede encontrar info en la [documentación oficial](https://docs.djangoproject.com/en/3.2/topics/auth/), especialmente el [istema de autentificación de Django](https://docs.djangoproject.com/en/3.2/topics/auth/default/). Ya existe una cuenta por defecto con las credenciales ```admin - admin``` con permisos de administrador.

Para el login social hay que emplear una cuenta de Google, se accede (de momento) sobre la URL: ```http://localhost:8000/teleasistencia```. Es fundamental emplear localhost en lugar de 127.0.0.1 por como está configurado la app en la consola de Google. Cuando se realizar una autentificación de tipo social, lo que nos importa para validar el resto de peticiones es el token generado para ese login, dicho token es un Bearer Token. Se puede consultar el token desde la interfaz de administración de Django. Si fuese necesario comprobar su uso, consultar la documentación que se encuentra en Postman para la petición GET de "Tipo_recurso_comunitario".


2. **Documentación sobre las entidades, E/R**: En el propio repositorio existe [un fichero de documentación](https://github.com/IES-Valle-Jerte/teleasistencia/blob/main/Documentaci%C3%B3n/01_Disenio.drawio) sobre el proyecto en el formato drawio. Para abrir este fichero, acceder a [https://www.draw.io/](https://www.draw.io/) y abrir un diagrama de "Device" y seleccionar el fichero.

3. **Modificación de modelos**: Los modelos del E/R anterior se encuentrar implementados en Django en el fichero ```Server/teleasistencia/teleasistenciaApp/models.py```. No hace falta trabajar con SQL, con Django siempre se trabaja directamente con [los modelos](https://docs.djangoproject.com/en/3.2/topics/db/models/). La base de datos que se está empleando es SQLlite, el fichero de la base de datos está en ```Server/teleasistencia/db.sqlite3```. Si hubiese que hacer cambios sobre los modelos habría que [realizar migraciones y aplicar esas migraciones](https://docs.djangoproject.com/en/3.2/topics/migrations/).

4. Consultas y modificación sobre los datos. Todas estas operaciones se realizan a través de los modelos, no hace falta SQL. Hay numerosos ejemplos en el código del proyecto, pero se recomienda consultar la [documentación oficial sobre Queries](https://docs.djangoproject.com/en/3.2/topics/db/queries/).

5. **Comunicación de dudas y resolución de las mismas**. Para contribuir en el proyecto y poder solicitar asistencia para resolver problemas se emplearán los [issues del repositorio principal](https://github.com/IES-Valle-Jerte/teleasistencia/issues).

## Manual del usuario

Cuando se avance con el desarrollo se rellenará este apartado