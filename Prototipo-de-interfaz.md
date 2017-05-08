# Prototipo de interfaz

### Página inicial
En la página principal, aparecerá una lista de recetas generadas, en principio, aleatoriamente. Además se ofrecerá la posibilidad de realizar una búsqueda rápida de recetas, así como la posibilidad de navegar por las categorías de la aplicación o subir una receta propia.
 
**Esta interfaz mostrará los datos recogidos a través de una llamada GET al recurso /recipes.**

Imagen del boceto de la página:

 ![index](https://github.com/jotaseme/recetea.me/blob/master/index.jpg)

### Pagina detalle receta
Esta es la pantalla que se mostrará cuando el usuario pinche en el listado inicial de recetas. Aquí, por tanto, se amplía la información de cada receta de tal forma que el usuario puede:
* Leer breve descripción de la receta
* Lista de etiquetas asociadas a dicha receta (serán hipervinculos a otras recetas etiquetadas con esa misma palabra)
* Lista de ingredientes
* Lista de los pasos a seguir para cocinar dicha receta

**Esta primera interfaz mostrará los datos recogidos a través de una llamada GET al recurso /recipes/{id_recipe}**

Imagen del boceto de la página:

Además, se ofrece la posibilidad al usuario de almacenar la receta en favoritos para no perder esa información en caso de querer realizar la receta de nuevo y también se ofrece la funcionalidad de añadir los ingredientes a una lista de la compra que servirá re recordatorio a la hora de comprar.

![detail](https://github.com/jotaseme/recetea.me/blob/master/recipe_detail.jpg)