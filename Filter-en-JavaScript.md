Filter es una utilidad dentro de JavaScript que permite encontrar el valor en un arreglo

dando uno de sus atributos.

## Forma convencional

Normalmente, si se quiere buscar un valor dentro de un arreglo, lo que se hace es una i-

teración del arreglo y dentro del mismo hacer una condición para evaluar cada uno de los

valores del arreglo y compararlo con el valor que se quiere encontrar, una vez encontrado

se puede guardar en una variable y fuera de la iteración operar con él.

Si se tiene por ejemplo el siguiente arreglo:

     resultData.push ({ 'Id': 1,
                        'Campo2': 2,
                        'Campo3': 3
                     });

Y se da click en una fila de una tabla específica, se puede obtener de ese click, el id,

sin embargo, si se quiere identificar ese registro y trabajar con otro campo se tiene que

hacer lo siguiente:

     handleRowActions(event){
       let clickedValue;
       for (var key in this.resultData){
         if (event.target.dataset.id == this.resultData[key].Id){
           clickedValue = this.resultData[key];
         }
       }
       console.log('Campo2: ',clickedValue.Campo2);
     }

## Forma óptima

Utilizando el filter, se puede ahorrar la iteración y la condición, resumiendo todo en
 
una sola línea como se muestra a continuación:

     handleRowActions(event){
       let clickedValue = this.resultData.filter(item=>item.Id == event.target.dataset.id)[0];
       console.log('Campo2: ',clickedValue.Campo2);
     }