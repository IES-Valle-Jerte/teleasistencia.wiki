Podemos hacer desde la interfaz de github o desde git con comando.

# Desde la interfaz de github

Tenemos que acceder a nuestro proyecto (al que queramos traer los cambios). Vamos a Code -> Fetch upstream (debajo de "Code") y seleccionamos "Fetch and merge". En el caso de no haber conflictos no tenemos que tocar anda más.
Si hay conflictos debemos de seleccionar "Open pull request". A continuación, con la flecha añadiremos los cambios si consideramos que tenemos que hacerlo.

# Desde git con comandos

0. Partimos de tener actualizada nuestra rama, sino hacemos un pull.
1. Nos vamos a la ruta del proyecto `cd teleasistencia`
2. Asociar nuestro repositorio con el de la nube (si hemos hecho un fork debería de estar hecho, dará error al ejecutar el comando) `git remote add upstream https://github.com/IES-Valle-Jerte/teleasistencia
`
3. Actualizar la información de ramas. No baja el contenido `git fetch upstream`
4. Vamos a la rama main o la rama que queramos actualizar `git checkout origin/main`
5. Comprobamos que los cambios, aún no se han actualizado, vemos los distintos commits `git log`
6. Añado los cambios de la rama upstream sobre main `git rebase upstream/main`
7. Comprobamos que los cambios, vemos que nos aparecen los commits de la rama que queremos traer `git log`
8. Resolvemos los cambios en el proyecto. 
Lo primero tenemos que ver los ficheros afectados, en pycharm se marcan con color rojo.
Lo segundo es resolver el conflicto, dejando la parte que nos interesa. Ejemplo:

```
class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
<<<<<<< HEAD
        fields = ['pk', 'name']
=======
        fields = ['url', "name'] 
>>>>>>> d6bde77 (Serialización tablas, ModelViewSet y urls) 
```
Resultado:

```
class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ['pk', 'name'] 
```

9. Hacemos un commit
10. Hacemos un push