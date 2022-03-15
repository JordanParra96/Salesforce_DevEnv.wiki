Las reglas de validación muchas veces pueden ser un dolor de cabeza tanto para los desarrolladores como para los mismos usuarios,

dependiendo de las políticas de seguridad de la organización para la cual se esté trabajando, aunque una regla esté rompiendo todo

el proceso a los usuarios no se pueden modificar directamente; también es posible que las reglas tengan que aplicar a cierto grupo de

usuarios específicos, perfiles etc.. Y a otros no. Es así como se hace necesario tener un tipo de manejo de reglas de validación que

se va a explicar a continuación.

## Forma convencional

La manera convencional que se maneja normalmente en las organizaciones es crear directamente la regla de validación por ejemplo

en un campo y realizar la lógica, excepciones y demás en la misma regla. A continuación se tiene de ejemplo una regla en el objeto

**cuenta** que valida que el campo **Account site** no pueda estar vacío:

![image](https://user-images.githubusercontent.com/55404707/158287280-a930d830-a673-4db9-a9c5-f556200c0544.png)
Si se realiza el ejemplo, se puede evidenciar que la regla de validación funciona:
![image](https://user-images.githubusercontent.com/55404707/158287556-ba22368b-e18e-46d9-ba55-29068e46fc2a.png)
Sin embargo, que sucede si por ejemplo para el perfil de administrador se requiere que esta regla no aparezca, la manera de hacer

esto usando la forma convencional es modificando la lógica directamente en la regla, y si se requiere que un usuario u otro perfil

necesiten esa excepción hay que realizar de nuevo una modificación, haciendo cada vez más tediosa la tarea y mas compleja la ló-

gica.

## Forma óptima

La manera óptima de realizar esto es tener una organización para manejar las reglas de validación, esto se puede hacer haciendo

uso de una **configuración personalizada**, que contenga un campo tipo **checkbox** por cada una de las reglas creadas, a conti-

nuación se muestra un ejemplo de la implementación de esta forma:

Como se explicó anteriormente, es necesario crear una **configuración personalizada**, en este caso se llama **Validation Manager Setting**:
![image](https://user-images.githubusercontent.com/55404707/158289493-05bab5bd-87eb-406f-87bd-e89da7665cf3.png)
Para la regla de validación de la cuenta llamada **Account Site**, se crea un campo de tipo **checkbox**:
![image](https://user-images.githubusercontent.com/55404707/158289582-556aa4a7-cde8-48ab-84e1-fa4859079cdc.png)
Como se puede notar el campo **checkbox** se deja por defecto como **sin check**.

Se crea un registro **por defecto** que aplicará para todos los usuarios y perfiles que no tengan creado su propio registro:
![image](https://user-images.githubusercontent.com/55404707/158289835-2e569aa5-820d-49e6-a4a3-9b15353977f9.png)
Ahora, por ejemplo si se quiere hacer excepción de un usuario específico se crea un registro con el check activado para

ese usuario:
![image](https://user-images.githubusercontent.com/55404707/158290027-35880c8f-baee-4222-bf90-ac439f18545f.png)
Por último en la regla de validación se modifica para que tenga en cuenta este campo dentro de la *configuración personalizada*:
![image](https://user-images.githubusercontent.com/55404707/158290231-dcc7ebce-0c6d-45cd-b16b-b1a19c302d60.png)
Esto lo que hace es **abstraer** completamente la lógica, es decir, sin importar las excepciones, no se debe tocar la lógica,

sino que por el contrario se maneja todo por medio de la configuración personalizada. Si se realiza la prueba, debido a

que tenemos la excepción, nos deja pasar sin problemas:
![image](https://user-images.githubusercontent.com/55404707/158290433-15fae289-48e3-444d-92c8-44654e11326e.png)
Si cambiamos el registro de la **configuración personalizada** para que exceptúe ahora el perfil **estándar**:
![image](https://user-images.githubusercontent.com/55404707/158290542-5e082230-66aa-4cf2-95d0-03b1de5709ee.png)
se puede evidenciar que la regla funciona de nuevo para el usuario administrador del sistema:
![image](https://user-images.githubusercontent.com/55404707/158290607-bf1262d5-d2b1-493b-9e7b-875f248e392d.png)



 

