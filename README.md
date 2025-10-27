Parte 2: Responde las siguientes preguntas:

¿Qué es el box model en CSS?
Es la forma en que CSS representa y calcula el espacio que ocupa cada elemento en la página.
Todo elemento se considera como una caja compuesta por:

Content: el área donde va el texto o imagen.
Padding: espacio entre el contenido y el borde.
Border: el borde del elemento.
Margin: espacio externo entre elementos.

¿Qué significa la propiedad y valor box-sizing:border-box?
Por defecto, CSS usa box-sizing: content-box, lo que significa que el width y height solo aplican al contenido, 
y el padding y border se suman aparte, lo que puede romper el diseño.
Con box-sizing: border-box, el padding y border se incluyen dentro del ancho y alto total, 
lo que hace que el tamaño del elemento sea más predecible.
