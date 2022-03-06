# Explicación del patrón Observer.
Se define como un mecanismo por el cual múltiples objetos son notificados de un evento que le ocurre al elemento al cual están observando. Está conformado por los conceptos (o clases) Observer y Subject. Subject es el que padece los eventos, y las instancias de Observer son las que reciben la información del evento que padece Subject. 

El subject tiene referencia a sus observers. A cada uno de ellos les aplica el mismo método notificando su actualización. Es el Subject también el que gestiona que observadores están pendientes o no de éste, por medio de métodos de agregación y eliminación. La idea es que los objetos de tipo observer sean distintos entre sí, para lo cual los observer deben implementar una interfaz o una herencia de modo que compartan método de actualización.

# Implementación del patrón Observer.

Se crearon los structs Publisher y Observer. Observer tiene un nombre y un método "variable" de acuerdo a su clase hija que rectifica la recepción del mensaje. A parte de ello se tiene un constructor y un destructor.

Publisher tiene nombre, una referencia a sus observadores (en este caso son máximo 20), la cantidad de subscriptores, constructor, destructor, agregación y eliminación de observador y un método "variable" de acuerdo a su clase hija que define la forma de envío del mensaje. Finalmente, tiene el método que ejecuta el envío de mensaje a cada uno de sus observadores.

A partir de ellos se procede a crear las clases hijas de cada uno. En el caso particular de mi programa, creé un struct "channel" que representa un canal de YouTube que deberá notificar que se encuentra en stream a su lista de "subscriptores", el struct de tipo Observer. En el archivo main se deben crear las instancias del canal dando como parámetro el nombre de éste, al igual que los subscriptores y sus nombres de usuario. Channel modifica el modo de envío de mensaje de Publisher, diciendo que se está enviando la notificación por YouTube. El subscriptor modifica la forma de recepción de mensaje, manifestando que se entera del stream y procede a entrar a él. Digo que se modifican porque estos métodos tienen por defecto un valor distinto (envío por email y recepción de mensaje genérico para las clases publisher y observer respectivamente)

Para este fin no hice uso de las interfaces, sino de herencia puesto que me pareció más sencillo e intuitivo de implementar y utilizar. Esto quiere decir que Channel es una clase hija de Publisher y Subscriber es una clase hija de observer. 

Si se quisiera diseñar otro struct, ya sea de tipo publisher o de tipo observer, es crucial que el primer parámetro sea su clase padre para los métodos que requieren sus clases padres. Éstos métodos hacen un cast entre structs.

`Add_Observer((Publisher_t*) channel, (Observer_t*) sub1);`

También es necesario modificar la función, pues así estamos aplicando el polimorfismo que requiere este patrón para funcionar bien. A continuación se muestra cómo hacerlo. 

![image](https://user-images.githubusercontent.com/71842389/156947133-ec881dd9-8cc3-4597-a5ff-10e16f068625.png)

En la definición del struct, se define también la función: `typedef void (*notification_way_t)(void *);`

![image](https://user-images.githubusercontent.com/71842389/156947147-740bcfb2-0b99-4270-b4f7-a0ca114854b7.png)

En el .c de channel, se creó un void propio, que expresa su forma de comunicación, y luego se asignó al void `notification_way_t` que se encuentra como parámetro de su clase padre Publisher.

Se hizo lo mismo con observer y subscriber respectivamente:

![image](https://user-images.githubusercontent.com/71842389/156947974-5996c05d-b52e-4921-92f3-db00c5ecbe38.png)

![image](https://user-images.githubusercontent.com/71842389/156947995-bacd8717-0453-4e41-9bf8-74bebd3286ca.png)
 
# Tutorial de uso

Si se piensan utilizar los structs que definí previamente, solo se debe modificar el main. Se debe crear una instancia de cada tipo (tanto publisher como observer) con los métodos _new y _ctor

![image](https://user-images.githubusercontent.com/71842389/156947464-a70d6450-c745-462f-9f27-2d970d301fef.png)

Hay que recordar que el observador necesita un nombre para ser creado.
Se crean las cantidades deseadas de observadores para un publisher, y se agregan con la función `Add_Observer(publisher, observer);`

Finalmente, para notificar que se envió un mensaje, se utliza la función `Publish(publisher);`

Para los casos del channel y subscriber, es exactamente el mismo proceso, con la única diferencia de que se debe hacer un casteo.

![image](https://user-images.githubusercontent.com/71842389/156947713-ab60a706-77da-4a40-be2d-0ece1dd90f17.png)

Tras ejecutar el comando ` Publish(publisher);` en consola aparecerá la forma de notificación definida por la instancia de publisher (en mi caso, channel), seguido de el recibido de cada uno de los observadores. En el main por defecto están tres casos en los que se puede evidenciar el funcionamiento del programa.
