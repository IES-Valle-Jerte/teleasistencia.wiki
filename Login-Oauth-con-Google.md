# Login con OAuth.

Para loguearse en el sistema se puede emplear OAuth de Google.

En las últimas versiones, solamente se permite OAuth a las web que sean seguras mediante https. Por ello se han incluido dos ficheros en el repositorio para los certificados SSL. Hay que tener en cuenta que los certificados son autogenerados y los navegadores los pueden marcar como no seguros. Cuando se lleve el desarrollo a producción habrá que comprar e instalar unos certificados para evitar que salgan como no seguros.

# Consola de desarrollador y configuración de Oauth.

Para configurar OAuth es necesario hacerlo desde la consola del desarrollador de google. Se configuró como un proyecto nuevo con las siguientes características:

![1Proyecto](https://ibb.co/vBTdKND)

Para continuar le dimos a habilitar la API:

![2HabilitarAPI](https://ibb.co/sPwpv6t)

Desde Credenciales se genera un nuevo ID de clientes OAuth 2.0

![3IDCliente Oauth](https://ibb.co/34NRWML)

Se ha configurado la redirección desde las URIs válidas. Cuando se lleve a producción habrá que añadir más uris válidas.

