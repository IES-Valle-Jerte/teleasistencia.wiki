# Login con OAuth.

Para loguearse en el sistema se puede emplear OAuth de Google.

En las últimas versiones, solamente se permite OAuth a las web que sean seguras mediante https. Por ello se han incluido dos ficheros en el repositorio para los certificados SSL. Hay que tener en cuenta que los certificados son autogenerados y los navegadores los pueden marcar como no seguros. 

En producción se compró un certificado válido (Antonio lo gestionó con Ionos). La clave y cert están subidos en el repositorio en la carpet **/certificados**. Para ver cómo se usan, echar un vistazo al script startFCTMaker.sh en /scripts.

# Consola de desarrollador y configuración de Oauth.

Para configurar OAuth es necesario hacerlo desde la consola del desarrollador de google. **Se configuró en Nov de 2021 como un proyecto nuevo para la cuenta de correo de FCTMaker** con las siguientes características:


![1Proyecto](https://i.ibb.co/rf2v5hh/image.png)

Para continuar le dimos a habilitar la API:

![2HabilitarAPI](https://i.ibb.co/z5RWh7N/image.png)

Desde Credenciales se genera un nuevo ID de clientes OAuth 2.0

![3IDCliente Oauth](https://i.ibb.co/FmwHJ0j/image.png)

Se ha configurado la redirección desde las URIs válidas. 


