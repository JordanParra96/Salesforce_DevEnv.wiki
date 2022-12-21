## ¿Qué es?

   Es una forma de actualizar registros sin necesidad de llamar una clase de apex, en la cual se hará uno o más llamados `SOQL` y operaciones

   `DML`, de esta manera se hace desde el archivo `JavaScript` del componente reduciendo el trabajo y la creación de código innecesario.

## Implementación

   La implementación de esta funcionalidad se explica con los siguientes pasos:

   En el `LWC` en cuestión se debe importar 'updateRecord' de la librería 'uiRecordApi':

      import { updateRecord } from 'lightning/uiRecordApi';

   Además, se deben importar los campos del objeto asignandoles un nombre, **obligatoriamente** se debe importar el `id`, y a partir de allí

   los campos que se deseen actualizar, en este ejemplo se importarán dos campos personalizados `field1__c` y `field2__c`:

      import ID_FIELD from '@salesforce/schema/Custom_Object__c.Id';
      import FIELD1_FIELD from '@salesforce/schema/Custom_Object__c.field1__c';
      import FIELD2_FIELD from '@salesforce/schema/Custom_Object__c.field2__c'; 