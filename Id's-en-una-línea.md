Esta entrada explica como tener un set de Id's de un objeto en una sola línea de código, cabe re-

saltar que esto es un resumen del blog original de Elkin  **Salesforce en español** que se puede en-

contrar [aquí](https://salesforceenespanol.medium.com/c%C3%B3mo-obtener-set-de-ids-en-una-sola-l%C3%ADnea-de-c%C3%B3digo-759463264188)

## Forma convencional:

Normalmente si se quiere tener solo los Id's de un objeto específico lo que se hace es lo siguiente:

Se crea una variable `set<Id>` donde se van a guardar los Id's de los registros.

Posteriormente, se crea otra variable del tipo `List<sObject>` donde se guarda la consulta del obje-

to con las condiciones que se prefieran.

Por último se realiza un for, recorriendo  esta última lista con los resultados de la consulta y se agre-

ga el Id de cada uno de los elementos a la lista `set<Id>` creada para ese fin:

     Set<Id> objIds = new Set<Id>();
     List<sObject> objQuery = [SELECT Id, Name FROM Sobject WHERE...];
     for (sObject obj: objQuery) {
       objIds.add(obj.Id);
     }

## Forma óptima:

La forma en la que se realiza esta asignación de Id's correctamente, en una sola línea de código es

la siguiente:

     Set<Id> objIds = (new Map<Id,sObject>([SELECT Id FROM sObject WHERE...])).keySet();