                                                      **Usos de los puentes**

Suponiendo el caso  de una universidad donde cada departamento puede tener su propia red Lan, debido a que no les importa lo que hagan los distintos departamento, sin embargo en algún momento va a surgir la necesidad de que estas redes interactúan y aquí es donde entran los puentes.
En cuanto a costo es más económico tener redes Lan en distintos edificios y conectarlas mediante puentes y fibra óptica, que tener todos los cables a un switch central, por otro lado una red con cables muy largos no funcionaría por la atenuación de la señal, la solución a esto es dividir la red Lan y conectarlos con puentes.
Aun si se cableara todas las estaciones posibles, mientras más estaciones se coloque menor será el ancho de banda promedio por estación, mientras que al usar puentes se puede no solo unir dos redes Lan sino mantener su capacidad.
Cuando los puentes deciden que enviar o no, están actuando como puertas contra incendios, para evitar que un solo nodo defectuoso haga fallar todo el sistema.
Para disponer fácilmente de estos beneficios, es necesario que los puentes sean trasparentes es decir que sean como puentes ideales.
 Para crear puentes transparentes se utilizan 2 algoritmos:
1.	Algoritmo de aprendizaje hacia atrás: para detener el tráfico que se envía a donde no es necesario
2.	Algoritmo de árbol de expansión: para romper los ciclos de los swithces cuando se conectan entre sí de manera no intencional. 

**Puentes de aprendizaje**

Los puentes se desarrollaron cuando se usaban redes Ethernet clásicas. Todas las topologías hoy en dia están compuestas de calbes punto a punto y switches, Los puentes funcionan de la misma forma en ambas configuración. Todas las estaciones conectadas al mismo puerto en un puente pertenecen al mismo dominio de colision, para enviar tramas se utiliza el protocolo CSMA/CD.
Para conectar redes Lan punto a punto mediante puentes, los hubs se conectan a un puente o preferiblemente se reemplazan con un puente para aumentar el desempeño.
Tambien se pueden conectar distintos tipo de cables a un puente.
Cada puente opera en modo promiscuo, es decir, aceptan cada una de las tramas que transmiten las estaciones conectadas a cada uno de sus puertos.
Un puente debe decidir si va a reenviar o a utilizar cada trama. Esta decisión se basa en la dirección de destino, una forma simple de implementar este esquema es mediante una gran trabla hash dentro del puente, en esta tabla se lista cada posible destino y a que puerto de salida pertenece.
Cuanto se conectan por primera vez los puentes , todas las tablas hash están vacias, ningún puente sabe donde están los destinos, razón por la cual se utiliza un algoritmo de inundación , que consiste en enviar todas las tramas que llegan con un destino desconocido se envían por todos los puertos a los que esta conectado el puente, menos por el que llegaron.
Para manejar topologías dinamicas, siempre que se realiza una entrada en una tabla hash se registra en la entradala hora de llegada de la trama, este algoritmo también significa que si una maquina esta inactivadurante algunos minutos, el traico destinado a ella se inundara hasta que la maquina misma envie una trama.
El procedimiento de enrutamiento depende del puerto por el que llegue y de la direcciona la cual este destinada, procedimiento:
1.	Si el puerto de destino es igual al de origen se desecha la trama
2.	Si el puerto de dirección y el de origen se reenvia la trama por el puerto de destino
3.	Si se desconoce el puerto de destino se realiza la inundación 
En ningún caso el puente deberá ver dentro de la trama y descubrir que transmiten un paquete IP. También hay que mencionar que un puente con k puertos tendrá k instancias de capas MAC y físicas 

**Puentes con árbol de expansión** 

 Se usan enlaces redundantes entre puentes para incrementar la confiabilidad, esto asegura que si se corta un enlace, la red no se dividirá en dos conjuntos de computadoras que no se pueden comunicar entre si. 
Las reduncias trae problemas adicionales porque crea ciclos en la topología, la solución a este problema consiste en que los puentes se comuniquen entre si y cubran la topología existente con un árbol de expansión que llegue a todos los puentes, es como un grafo en el que los puentes son los nodos, y los enlaces punto a punto son los bordes, el grafo se puede reducir a un árbol de expansión, el cual no tienen ciclos por definición. Si usamos este árbol de expansión, hay exactamente una ruta de cada estación a cada una de las demás estaciones, todos los reenvios entre las estaciones se hacen a través de un árbol de expansión y como existen una única ruta de cada origen a cada destino, es imposible que se produzcan ciclos. 
Para construir el árbol de expansión, los puentes ejecutan un algoritmo distribuido, cada puente difunde en forma periódica un mensajede configuración a través de todos sus puertos hacia sus vecinos y procesa los mensajes que llegan de otros puentes. Lo primero es escoger una conexión que sea la raíz, los puentes seleccionan la conexión con el menor identificadorpara que sea la raíz, luego se contruye un árbol con las rutas mas cortas de la raíz a cada uno de los puentes, cada puentes recuerda la ruta mas corta que encuentra hacia la raíz, luego desactivan los puertos 	que no forman parte de la ruta mas corta.
Este algortimo se invento por Radia Perlman, tenia una semana lo hizo en 1 dia y escribió un poema.

"Creo que nunca veré
Un grafo más encantador que un árbol.
Un árbol cuya propiedad crucial
Es la conectividad sin ciclos.
Un árbol que debe ser capaz de extenderse.
Para que los paquetes puedan llegar a cada LAN.
Primero hay que seleccionar la raíz
Se elije mediante ID.
Se trazan las rutas de menor costo desde la raíz
En el árbol se establecen estas rutas.
La gente como yo hace una red
Y después los puentes encuentran un árbol de expansión" 

Este algoritmo se estandarizo como IEEE 802.1D

Repetidores, hubs, puentes, switches, enrutadores y puertas de enlace

La clave para entender estos dispositivos es tener en cuenta que operan en distintas capas.
**Repetidores:** dispositivos analógicos que funcionan con señales de los cables a los que están conectados, estos comprenden simbolos que codifican bits como voltios.
**Hubs:** tiene varias líneas de entrada que unen de manera eléctrica, las tramas que llegan a cualquiera de las líneas se envían por todas las demás. Todas las líneas que convergen en un hub deben operar a la misma velocidad, no amplifican señales entrantes, están diseñado para múltiples entradas.
Los puentes ofrecen un desempeño muy superior al de los hubs. Aunque los puentes se se diseñaron originalmente para poder unir distintos tipos de redes Lan, sin embargo esto nunca funiono bien debido a las diferencias entre las redes Lan
**Switches:** son otro nombre para los puentes modernos, las diferencias son mas comerciales que técnicas
**Puertas de enlace de transporte:** estos dispositivos conectan dos computadores que utilizan diferentes protocolos de transporte orientados a conexión, puede copiar los paquetes de una conexión a la otra y darles el formato que necesiten , pueden traducir los mensajes de un formato a otro.

**Redes Lan virtuales.**

Anteriormente todos los computadores en una red LAN estaban conectados por unos cables amarillos, que recorrían todos los edificios de oficias, sin importar a que Lan pertenecía cada computador. Todo esto cambio por el surgimiento de los cables de par trenzado y los hubs en 1990. 
En la actualidad los cables han cambiado y los hubs se han convertido en switches, pero el patrón de cableado es el mismo, si una empresa necesita k redes Lan, podría comprar k switches.
A los administradores de red prefieren a los usuarios en redes Lan para reflejar la estructura de la organización , por 3 raazones:
1.	Seguridad, se puede poner los servidores web y otras computadores para uso publico, pero en el caso de tener información que no debe salir de un deperetamento se agrupa en otra red LAN
2.	Carga, algunas redes LAN se utilizan mas que otras y en ocasiones podría ser conveniente separarlas
3.	Trafico de difusión, los puentes difunden el trafico cuando no conocen la ubicación de destino, y los protocolos de capas superiores también usan la difusión, “cuando se envía una trama, se envía con la pregunta quien posee la dirección IP y espera la respuesta. 
Cuando los fabricantes de redes empezaron a trabajar en una forma de cablear un edificio mediante software,  surge el concepto de VLAN ( LAN VIRTUAL) 
Las redes VLAN  se basan en switches especialmente diseñados para este propósito. Para configurar una VLAN, el administrador decide cuantas VLAN habrá, y que computadoras estarán en ellas y su nombre.
Para que las VLAN funcionen correctamente, es necesario establecer tablas de configuración en los puentes, aquí se indican que VLAN se pueden acceder a través de que puertos.

