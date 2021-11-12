#IMPORTANTE: 

**ESTA PÁGINA DE LA WIKI SE MANTIENE COMO REFERENCIA, POR SI FUESE NECESARIA PARA UN FUTURO**


# Login con OAuth.

Para loguearse en el sistema se puede emplear OAuth de Google.

En las últimas versiones, solamente se permite OAuth a las web que sean seguras mediante https. Por ello se han incluido dos ficheros en el repositorio para los certificados SSL. Hay que tener en cuenta que los certificados son autogenerados y los navegadores los pueden marcar como no seguros. 

Cuando se lleve a producción será necesario cambiar esas credenciales por unas válidas firmadas.

# Consola de desarrollador y configuración de Oauth.

Para configurar OAuth es necesario hacerlo desde la consola del desarrollador de google. **Se configuró en Nov de 2021 como un proyecto nuevo para la cuenta de correo de teleasistencia** con las siguientes características:

1. Creación del proyecto

![1Proyecto](https://i.ibb.co/rf2v5hh/image.png)

2. Habilitar la API.

![2HabilitarAPI](https://i.ibb.co/z5RWh7N/image.png)

3. Pantalla de consentimiento nueva como **Externo**.

![3Externo](https://i.ibb.co/NTqzZq5/image.png)

Con las siguientes características:

![4Configuración pantalla](https://i.ibb.co/ZXxCRyW/image.png)

4. Credenciales nuevas para ID de cliente OAuth. Es una Aplicación Web. Agregamos las urls que necesitamos de local (habrá que añadir más cuando se lleve a producción):

![5URis redirección.](https://i.ibb.co/1Mg838q/image.png)


