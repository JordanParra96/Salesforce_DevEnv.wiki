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

   Luego, en el método, función o acción en el que se desee actualizar los campos, se declara una constante para guardar los campos de la

   siguiente manera:

      const fields = {};

   Justo después se empieza a llenar el arreglo con cada uno de los campos y los valores que se desean colocar:
   
      fields[ID_FIELD.fieldApiName] = this.recordId;
      fields[FIELD1_FIELD.fieldApiName] = 'field 1 updated';
      fields[FIELD2_FIELD.fieldApiName] = 'field 2 updated';

   Ahora se declara una nueva constante para asignar dicho arreglo:

      const recordInput = { fields };

   Y por último se usa la palabra reservada updateRecord y entre paréntesis la constante recordInput:

      updateRecord(recordInput);

   El código completo en el `LWC` queda de la siguiente manera:

      import { LightningElement, api } from 'lwc';
      import { updateRecord } from 'lightning/uiRecordApi';
      import ID_FIELD from '@salesforce/schema/Custom_Object__c.Id';
      import FIELD1_FIELD from '@salesforce/schema/Custom_Object__c.field1__c';
      import FIELD2_FIELD from '@salesforce/schema/Custom_Object__c.field2__c';
   
      export default class myCustomLWC extends LightningElement {
        @api recordId;

        handleCustomEvent(event){
          const fields = {};
          fields[ID_FIELD.fieldApiName] = this.recordId;
          fields[FIELD1_FIELD.fieldApiName] = 'field 1 updated';
          fields[FIELD2_FIELD.fieldApiName] = 'field 2 updated';
          const recordInput = { fields };
          updateRecord(recordInput);
        }
      }