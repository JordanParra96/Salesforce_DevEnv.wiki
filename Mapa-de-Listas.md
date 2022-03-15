Es recurrente encontrarse con la necesidad de tener que relacionar un `objeto` con una lista de `objetos relacionados`,

para hacer esto, es necesario hacer un mapa que contenga como llave el Id del objeto y como valores la lista de regis-

tros relacionados; sin embargo, hacer esto puede resultar tedioso y no queda muy claro como hacerlo realmente, con

lo cual aqui se detalla un ejemplo para su uso.

## Implementación

Lo primero que hay que hacer es crear el mapa que va a contener la información que tendrá la siguiente estructura:

             Map<Id, List<relatedObject>> mapRelatedObject = new Map<Id, List<relatedIbject>>();

Posteriormente, se crea una variable de tipo List<relatedObject> que se va a recorrer a continuación, si se quiere ahorrar una variable,

no es necesario crearla sino enviarla directamente en el for:

             List<relatedObject> lstRelatedObj= [SELECT Id, Name FROM relatedObject WHERE...];

Ahora, se realiza un for para poder recorrer dicha lista, o como dije anteriormente, en la misma definición del **for** ha-

cer la consulta:

             for (relatedObject relObj: lstRelatedObj)

Una vez dentro del for, se debe hacer una validación preguntando si el mapa creado `mapRelatedObject` contiene de

llave el Id del objeto principal (relacionado con el objeto hijo que estamos recorriendo), si es así, nos ubicamos  en 

esa posición y agregamos el valor a la lista de dicha llave:

            if (mapRelatedObject.containsKey(relObj.parentId)) {
                mapRelatedObject.get(relObj.parentId).add(relObj);
            }...

Si no se cumple la condición, quiere decir que la llave no existe aún en el mapa, con lo cual se procede a colocar el

valor en la llave y crear la nueva lista de registros relacionados para esa llave:

            else {
                mapRelatedObject.put(relObj.parentId, new List <relatedObject> {relObj});
            }

El código completo al final queda de la siguiente manera:

            Map<Id, List<relatedObject>> mapRelatedObject = new Map<Id, List<relatedIbject>>();

            for (relatedObject relObj: [SELECT Id, Name FROM relatedObject WHERE...]) {

              if (mapRelatedObject.containsKey(relObj.parentId)) {
                 mapRelatedObject.get(relObj.parentId).add(relObj);
              } else {
                 mapRelatedObject.put(relObj.parentId, new List <relatedObject> {relObj});
              }

            }