Es recurrente encontrarse con la necesidad de tener que relacionar un `objeto` con una lista de `objetos relacionados`,

para hacer esto, es necesario hacer un mapa que contenga como llave el Id del objeto y como valores la lista de regis-

tros relacionados; sin embargo, hacer esto puede resultar tedioso y no queda muy claro como hacerlo realmente, con

lo cual aqui se detalla un ejemplo para su uso.

## Implementación:

Lo primero que hay que hacer es crear el mapa que va a contener la información que tendrá la siguiente estructura:

`Map<Id, List<relatedObject>> mapRelatedObject = new Map<Id, List<relatedIbject>>();`

Posteriormente, se crea una variable de tipo List<relatedObject> que se va a recorrer a continuación, si se quiere ahorrar una variable,

no es necesario crearla sino enviarla directamente en el for:

`List<relatedObject> lstObj= [SELECT Id, Name FROM relatedObject WHERE...];`

Ahora, se realiza un for para poder recorrer dicha lista, o como dije anteriormente, en la misma definición del for hacer la consulta:

`for (relatedObject relObj: lstObj)`



