## ¿Qué es?

Es una ventana emergente que se puede personalizar para mostrar mensajes de cualquier tipo (error, información, advertencia, éxito) pudiendo

cambiar su estilo, botones a mostrar y mensaje.

## Implementación

La implementación del Modal Pop-Up se explica con los siguientes pasos:

   Usando visual studio code, es necesario crear un nuevo LWC, cuyo `HTML` debe contener los siguientes tags: `lightning-modal-header`,

   `lightning-modal-body`, `lightning-modal-footer` como se puede ver a continuación

      <template>
        <lightning-modal-header label={headerText} style={modalStyle}></lightning-modal-header>
        <lightning-modal-body>
          {content}
        </lightning-modal-body>
        <lightning-modal-footer>
          <template for:each={btns} for:item="btn">
            <lightning-button class="slds-m-left_x-small" onclick={handleClick} data-id={btn.id} key={btn.id} label={btn.label} variant={variantType}>
            </lightning-button>
          </template>   
        </lightning-modal-footer>
      </template>

   Como se puede ver, hay algunas variables creadas para poder pasar como parámetro al `Modal Pop-Up`, esto con el fin de hacerlo reutili-

   zable, `headerText` indica el mensaje que llevará en la parte superior, `modalStyle` para cambiar el color -_por ejemplo_- del encabezado,

   `content` para pasar por parámetro el mensaje de nuestra ventana emergente, `btn` para pasar como **objeto** _(con sus propiedades)_ los

   botones que se quieren utilizar y `variantType` para pasar como parámetro el estilo de los botones.

   Posterior a esto, se debe configurar el archivo `JS` del componente importando las siguientes utilidades:

      import { api } from 'lwc';
      import LightningModal from 'lightning/modal';

   La utilidad **api** se importa ya que es necesaria para colocar valores públicos, en este caso se va a pasar la información de la ventana

   por parámetro por lo que es necesaria, además la propiedad **LightningModal** es la palabra reservada de la librería 'lightning/modal' pa-

   ra contruir estas ventanas emergentes personalizadas.

   A continuación, en el cuerpo del archivo hay que `extender` la palabra reservada `LightningModal` como se muestra a continuación, su-

   poniendo que el `LWC` se llama `myModalPopUp`:

      export default class myModalPopUp extends LightningModal {

   Ahora, ya dentro del cuerpo del archivo, se colocan y exponen las propiedades que se van a usar en el modal, antecedida cada una de

   dichas propiedades por la notación `@api`:

      @api content;
      @api headerText;
      @api btns = [];
      @api variantType;
      @api modalStyle;

   Cabe resaltar que la propiedad `btns` está definida como objeto ya que eso es lo que se espera recibir, un objeto de varios elementos,

   en el `html` se definió que el `key` de los botones iba a ser uno de esos elementos, el `id` mientras que el `label` de los botones iba a ser

   el otro elemento de dicho objeto `label`, los cuales se detallarán más adelante.

   Por último, es necesario definir el método que se va a ejecutar en la acción `onClick` del o de los botones:

      handleClick(event) {
        this.close(event.target.dataset.id);
      }

   Como se puede observar, la función `this.close`, lo que hace es cerrar la ventana emergente y devolver lo que se indica entre paréntesis,

   en este caso se va a devolver el id, la implementación completa del archivo `JS` es la siguiente:

      import { api } from 'lwc';
      import LightningModal from 'lightning/modal';

      export default class myModalPopUp extends LightningModal {
        @api content;
        @api headerText;
        @api btns = [];
        @api variantType;
        @api modalStyle;

        handleClick(event) {
          this.close(event.target.dataset.id);
        }
      }  

   Eso es todo por la implementación del nuevo `LWC`, ahora a continuación se detallará una vez construido como llamarlo y pasar los paráme-

   tros requeridos.

   En el `LWC` en el cual se quiere llamar la ventana emergente personalizada, se debe _importar_ el componente de la siguiente manera:

      import myModalPopUp from 'c/uppLightningModal';
   
   Donde `myModalPopUp` es el nombre del componente que se acaba de crear.

   Dentro del cuerpo del `LWC`, se declara una variable para guardar lo que retorna el botón, en este caso se va a llamar `myModalResult`.

   Ahora, en la función, método o acción que se quiera llamar el modal, se llama `myModalResult` para guardar el resultado y seguido de

   esto se coloca el nombre del componente .open y entre paréntesis los parámetros que se le quieren pasar + los obligarios como se puede

   ver a continuación:

      this.myModalResult = myModalPopUp.open({
                                               size: 'small',
                                               variantType: 'brand-outline',
                                               description: 'Modal example',
                                               content: 'this is a modal example body',
                                               headerText: 'This is header',
                                               modalStyle: '--sds-c-modal-header-color-background: #fe9339;',
                                               btns: [
                                                       { id: 'YES', label: 'YES' },
                                                       { id: 'NO', label: 'NO' },
                                                     ],
                                           }); 

   Como se puede observar en el parámetro `btns`, se pasa un objeto con la cantidad de botones que se quieren manejar y los elementos `id`

   y 'label'.

   Por último, ya sabiendo los `ids` en los botones que se enviaron se puede realizar una condición con el resultado para manejar el retor-

   de la siguiente manera:

      if (this.myModalResult == 'YES'){
        //haz algo
      } else if (this.myModalResult == 'NO'){
        //haz otra cosa
      }

   El código completo por parte del `LWC` que llama al modal se ve de la siguiente manera:

      import { LightningElement } from 'lwc';
      import myModalPopUp from 'c/uppLightningModal';
      
      export default class myParentLWC extends LightningElement {
        myModalResult;

        async handleModal(event){
          this.myModalResult = await myModalPopUp.open({
                                                          size: 'small',
                                                          variantType: 'brand-outline',
                                                          description: 'Modal example',
                                                          content: 'this is a modal example body',
                                                          headerText: 'This is header',
                                                          modalStyle: '--sds-c-modal-header-color-background: #fe9339;',
                                                          btns: [
                                                                  { id: 'YES', label: 'YES' },
                                                                  { id: 'NO', label: 'NO' },
                                                                ],
                                                     });
        }
        if (this.myModalResult == 'YES'){
          //haz algo
        } else if (this.myModalResult == 'NO'){
          //haz otra cosa
        }
      }  
      