## ¿Qué es?

Es una forma en la cual se pueden comunicar dos LWC que no tienen relación entre si, de esta manera se puede realizar la actualización

o renderización de un componente basado en la actualización de datos de otro.

## Implementación

La implementación del MessageService se explica con los siguientes pasos:

   Usando visual studio code, es necesario crear un canal de mensajes, para ello se debe hacer el retrieve del folder que contiene los canales

   existentes (aunque no se haya creado aún ninguno), a continuación se muestra la definición de `package.xml` a la que se debe hacer retrieve:
      
      <?xml version="1.0" encoding="UTF-8"?>
      <Package xmlns="http://soap.sforce.com/2006/04/metadata">
        <types>
          <members>*</members>
          <name>LightningMessageChannel</name>
        </types>
        <version>47.0</version>
      </Package>

   Una vez hecho el retrieve, aparecerá una nueva carpeta llamada `messageChannels`, dentro de esta, hay que crear un nuevo archivo con el siguiente 

   formato:

      yourMessageChannelName.messageChannel-meta.xml

   Dentro del archivo, se debe escribir la definición del mismo con el siguiente formato:

      <?xml version="1.0" encoding="UTF-8"?>
      <LightningMessageChannel xmlns="http://soap.sforce.com/2006/04/metadata">
      
        <masterLabel>YourMessageChannelName</masterLabel>
        <isExposed>true</isExposed>	
        <description>This is a sample Lightning Message Channel.</description>
        <lightningMessageFields>
          <fieldName>recordId</fieldName>
          <description>This is data parameter that you want to send through LMS</description>
        </lightningMessageFields>
        <lightningMessageFields>
          <fieldName>recordData</fieldName>
          <description>This is another data parameter</description>
        </lightningMessageFields>

      </LightningMessageChannel>

   Por último se debe realizar el deploy y queda hecho el canal.

   Ahora, en el componente que lanza el evento (es decir el componente que avisa que se actualizó) se deben importar las siguientes líneas:

      import { publish, MessageContext } from 'lightning/messageService';
      import yourMessageChannel from '@salesforce/messageChannel/yourMessageChannelName__c'

   Donde `yourMessageChannelName__c` es en nombre del canal de mensajes.

   Justo después de declarar todas las variables se debe declarar lo siguiente:

     @wire(MessageContext)
     messageContext;

   Ahora, en el método que lanza el evento de actualización que se quiere notificar, hay que colocar lo siguiente:

     const payload = { recordId: this.recordId };
     console.log('calling publish');
     publish(this.messageContext, yourMessageChannel, payload);
     console.log('published');

   Con esto se publica correctamente el mensaje.

   En el componente que escucha y se quiere conectar con el primero, hay que importar lo siguiente:

     import { refreshApex } from '@salesforce/apex';
     import {
		subscribe,
		unsubscribe,
		APPLICATION_SCOPE,
		MessageContext,
	    } from 'lightning/messageService';
      import yourMessageChannel from '@salesforce/messageChannel/yourMessageChannelName__c'

   En la sección de variables, hay que declarar tantas como métodos que se quieran refrescar, ejemplo, si son 3 métodos,

   deben existir 3 variables:

     wiredEjemplo1;
     wiredEjemplo2;
     wiredEjemplo3;

   **IMPORTANTE**: Los métodos en este controlador que se quieren refrescar deben ser con @wire, ya que este adaptador refresca depende del evento,

   mientras el `connectedCallback` solo se ejecuta UNA vez al cargar el componente.

   Dentro del metodo que se quiere refrescar debe existir la variable y asignar el response:

     this.wiredEjemplo1 = response;
     let error = response && response.error;
     let data = response && response.data;
     if(data){
       // Lógica si retorna exitosamente del controlador
     } else if(error) {
       // Lógica si existe un error 
     }

   Después de todos los métodos (dentro del export), se debe declarar las siguientes variables:
   
     @wire(MessageContext)
     messageContext;

   Luego el siguiente método que suscribe el componente al canal de mensajes:

     // Encapsulate logic for Lightning message service subscribe and unsubsubscribe
     subscribeToMessageChannel() {
        if (!this.subscription) {
            this.subscription = subscribe(
                this.messageContext,
                casehighlightsConChange,
                (message) => this.handleMessage(message),
                { scope: APPLICATION_SCOPE }
            );
        }
     }

   Y el siguiente método similar al anterior que se desuscribe el componente al canal de mensajes:

       unsubscribeToMessageChannel() {
         unsubscribe(this.subscription);
         this.subscription = null;
       }

   Luego este método que hace referencia a lo que hace el cmp que escucha cuando se dispara el evento:
   
     // Handler for message received by component
     handleMessage(message) {
        console.log('attempting to refresh');
        refreshApex(this.wiredEjemplo1);
        refreshApex(this.wiredEjemplo2);
        refreshApex(this.wiredEjemplo3);
     }

   En este caso como se puede ver si se quiere refrescar, se coloca el método **refreshApex()** y dentro la variable del método a refrescar (se debe 
   
   colocar el método por cada variable)

   En el `connectedCallback` se llama el método de suscripción al canal:

     // Standard lifecycle hooks used to subscribe and unsubsubscribe to the message channel
     connectedCallback() {
        this.subscribeToMessageChannel();
     }

   Y por último el método de desconexión:

     disconnectedCallback() {
        this.unsubscribeToMessageChannel();
    }