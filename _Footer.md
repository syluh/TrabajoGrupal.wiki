## ¿Qúe es el JavaDoc?
#### El comando JavaDoc analiza las declaraciones y los comentarios de la documentación en un conjunto de archivos fuente de Java y produce un conjunto correspondiente de páginas HTML que describen (por defecto) las clases públicas y protegidas, clases anidadas (pero no clases internas anónimas), interfaces, constructores, métodos y campos. Puede utilizar el comando JavaDoc para generar la documentación de la API o la documentación de implementación para un conjunto de archivos fuente.

Puede ejecutar el comando JavaDoc en paquetes completos, archivos fuente individuales o ambos. Al documentar paquetes completos, puede usar la opción -subpackages para recorrer de forma recursiva un directorio y sus subdirectorios, o para pasar una lista explícita de nombres de paquetes. Cuando documente archivos fuente individuales, pase una lista de nombres de archivos fuente Java.
## ¿Qué se debe incluir al documentar una clase?
#### 1. Nombre de la clase, descripción general, número de versión, nombre de autores.
#### 2. Documentación de cada constructor o método (especialmente los públicos) incluyendo: nombre del constructor o método, tipo de retorno, nombres y tipos de parámetros si los hay, descripción general, descripción de parámetros (si los hay), descripción del valor que devuelve.

## Tags para JavaDoc

| TAG | DESCRIPCIÓN | COMPRENDE 
--- | ---: | :---:
@author | Nombre del desarrollador | Nombre autor o autores
@deprecated | Indica que el método o clase es obsoleto (propio de versiones anteriores) y que no se recomienda su uso | Descripción
@param | Definición de un parámetro de un método, es requerido para todos los parámetros del método | Nombre de parámetro y descripción
@return | Informa de lo que devuelve el método, no se aplica en constructores o métodos "void" | Descripción del valor de retorno
@see | Asocia con otro método o clase | Referencia cruzada -referencia- (#método(); clase#método(); paquete.clase; paquete.clase#método()).
@version | Versión del método o clase | Versión

## ¿Qué son los doclets?
#### Los doclets son clases en Java que utilizan la API doclet para especificar el contenido y el formato de la salida de la herramienta javadoc, de forma predeterminada la herramienta javadoc utiliza el doclet estándar proporcionado por Sun Microsystems para generar documentación de la API en formato HTML.

![](http://3.bp.blogspot.com/-bYgpHuN9ylc/T-DDgMyrCNI/AAAAAAAADmA/RyfakCnXZe4/s1600/ojo-al-dato.gif)

#### - El doclet estándar no valida el contenido de los comentarios de la documentación para verificar su conformidad ni intenta corregir ningún error en los comentarios de la documentación. Tenga mayor énfasis en que pueden surgir al generar una salida no conforme o una salida que contenga contenido ejecutable, como JavaScript, al ejecutar el comando javadoc. El doclet estándar proporciona la opción -Xdoclint para ayudarlo a detectar problemas comunes en los comentarios de la documentación; sin embargo, también se recomienda verificar la salida generada con las herramientas de verificación y conformidad apropiadas.
#### - Las variables de instancia o de clase no se suelen documentar  a nivel de javadoc.


