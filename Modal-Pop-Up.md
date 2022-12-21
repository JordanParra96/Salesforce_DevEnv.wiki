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

   `content` para pasar por parámetro el mensaje de nuestra ventana emergente y `btn` para pasar como **objeto** _(con sus propiedades)_ los

   botones que se quieren utilizar.

    