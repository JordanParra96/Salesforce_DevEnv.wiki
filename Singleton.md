## ¿Qué es?

La idea de este patrón de diseño es evitar que en una transacción (sea modificación, creación, eliminación), el  siste-

ma entre más de una vez en una consulta.

## Implementación Singleton

La implementación del singleton se explica con los siguientes pasos:

### 1. Creación de una variable estática:

   Se crea una variable estática en la clase (fuera de los métodos) que puede ser privada (solo la ve la clase en la que
   
   se encuentra) y es de tipo set<Id>, esto se hace para poder consultar y validar sobre Id's de los registros y no compro-

   meter más procesamiento:

   `private static Set<Id> lstCache = new  Set<Id>();`

### 2. Creación de una variable local:

   Se crea ahora dentro del método donde se encuentra la consulta, una variable tipo lista que puede ser de tipo ob-

   jeto (el objeto recibido) `List<sObject>` o de tipo Id `List<Id>`, esta lista va a contener los Id's que se tienen   cada

   vez que entre al método:

   `List<sObject> lstCurrent = new List<sObject>();`

### 3. Llenar las listas:
   
   Una vez se tengan creadas las dos listas y antes de realizar la consulta, se recorre en un `for` todos los registros

   recibidos y se pregunta si la lista estática **NO** contiene el Id del registro, si es así se adiciona el registro a la lista

   local `lstCurrent` y se agrega el Id a la lista estática `lstCache`, en caso contrario (que la lista  estática contenga

   el Id) no se adiciona el registro a ninguna lista:

     for(Sobject obj : (List<sObject>)Trigger.new){

            if (!lstCache.contains(obj.Id)){
                lstCurrent.add(sObject);
                lstCache.add(sObject.Id);
            }
     }

### 4. Realizar validación:
   
   Por último se realiza la validación para que entre a realizar la consulta, validando que la lista local `lstCurrent`

   no se encuentre vacía, si no se encuentra vacía quiere decir que el registro que está entrando no había entra-

   do antes permitiendo que se ejecute la consulta correctamente:

     if (lstCurrent.size() > 0){

            ownerCases = [SELECT Id, Status, OwnerId FROM sObject WHERE ..];
     }

