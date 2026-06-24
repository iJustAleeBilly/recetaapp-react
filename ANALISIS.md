Componente:

¿Dónde lo usas en este problema?
En la agenda, por ejemplo 'Agenda', 'Formulario' y 'ListaContactos'

¿Por qué es el adecuado?
Permite dividir la aplicación en partes reutilizables y más fáciles de mantener

JSX:

¿Donde lo usas en este problema?
En el código que muestra formularios, botones, listas y títulos

¿Porque es el adecuado?
Permite escribir la interfaz de forma similar a HTML dentro de JavaScript

Props:

¿Dónde lo usas en este problema?
Las props se usan para pasar datos o funciones desde un componente padre hacia un componente hijo

¿Por qué es el adecuado?
porque en react el flujo de datos es solo de arriba hacia abajo. Las props permiten que los componentes sean mas dinamicos y se puedan volver a utilizar

Estado (UseState):

¿Dónde lo usas en este problema?
Para guardar la lista de contactos/tareas y los datos ingresados en el formulario

¿Por qué es el adecuado?
Permite actualizar la interfaz automáticamente cuando cambian los datos

Renderizado de listas (.map + key):

¿Dónde lo usas en este problema?
Para mostrar todos los contactos o tareas registrados

¿Por qué es el adecuado?
Permite generar elementos dinámicamente a partir de un arreglo

Renderizado condicional:

¿Dónde lo usas en este problema?
Para mostrar mensajes como "No hay contactos registrados" o para mostrar/ocultar formularios

¿Por qué es el adecuado?
Permite cambiar la interfaz según el estado de la aplicación

Preguntas: 
1. ¿Qué ventaja tiene dividir la agenda en componentes en lugar de escribir todo en un solo archivo?

La ventaja es que hace que el codigo sea ordenado, como cada componente tiene una funcion en especifico lo hace mas facil el encontrar errores. Tambien los componentes se pueden reutilizar en otros lugares de la app

2. ¿Qué diferencia hay entre props y estado en tu solución? Da un ejemplo concreto de cada uno.

La diferencia es que los props son datos que vienen de otro componente, mientras que el estado son datos del propio componente. Por ejemplo un prop puede ser la lista de contactos enviados a la app. En cambio el estado podria ser el nombre de usuario que está escribiendo en el formulario o la lista de contactos guardada