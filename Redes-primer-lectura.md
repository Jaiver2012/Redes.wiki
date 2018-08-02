**Apuntes Redes**

Protocolos TCP Y UDP->hacen que el desarrollo en red sea más sencillo y eficiente
Java.net proporciona acceso a TCP, UDP E IP
InetAddres-> Proporciona las direcciones IP utilizadas para ubicar extremos de las conexiones TCP
La clase Socket se utiliza para crear las conexiones TCP. //Este es un canal de comunicación orientado a bytes.


**¿QUÉ ES UNA RED?**

Una red es definida como el sistema de interacción entre dispositivos especialmente autónomos, en donde se realiza un intercambio de información y en donde los dispositivos se encuentran en distintos lugares
Dispositivo autónomo: son aquellos que son capaces de solicitar un servicio a otro dispositivo cuando lo requieran.
Las redes nacen de la necesidad de compartir datos con otras personas instantáneamente.
En una red se puede compartir desde datos y documentos hasta distintos dispositivos de hardware.

**Ventajas:**
1.   Se reducen costos, al compartir periféricos
2.   Estandarización de aplicaciones
3.   Obtención oportuna de datos
4.   Mejor organización y comunicación 

**Elementos de una red**

Los elementos de la red se dividen en dos grupos:
1.	Elementos físicos: nodos y enlaces
2.	Elementos lógicos: software de comunicación y control y la administración de la red

**Componentes en común de todas las redes:**
1.	Servidores: Proporcionan recursos a los usuarios
2.	Clientes: Son los que tienen acceso a dichos recursos
3.	Medios: la conexión de los equipos
4.	Datos compartidos: archivos que los servidores dan
5.	Recursos: archivos y recursos periféricos

**Clasificación de las redes**
Para clasificar las redes se tiene en cuenta su distancia geográfica
1.	Redes Área local (LAN): Local área network, estas son las redes mas pequeñas, la cantidad de equipos en la red y la distancia de ellos son limitados, siempre están ubicados dentro de un mismo edificio.
2.	Redes de área amplia (WAN): Wide área network, esta red es mas grande, su extensión geográfica ha crecido y la cantidad de usuarios puede ser de decenas de millares, es una red lenta y con muchos errores.
3.	Redes metropolitanas (MAN): Metropolitan área network, estas redes tienen un tamaño intermedio entre las LAN Y LAS WAN, suelen pertenecer a varias organizaciones para poder compartir recursos a nivel regional de una forma más rápida porque utiliza fibra óptica
Estructura de una red

**Topología:** patrón de geométrico o forma de configurar la red.
La estructura de una red está compuesta por:
1.	Maquinas Host o interconectadas
2.	Subred de comunicaciones, que se encarga de transportar mensajes entre los Hosts

Existen tres topologías básicas:
1.	Bus: Es la más sencilla, consiste en solo una línea principal, es difícil detectar los fallos, si falla uno los demás siguen funcionando bien. 
2.	Anillo: Todos los equipos están conectados entre sí, si falla uno toda la red falla y el mensaje pasa por cada equipo
3.	Estrella: Todos los equipos están conectados al concentrador, el cual es el equipo central y funciona como conmutador, si este falla todos los demás también, pero si otro falla la red continúa funcionando

Para que una red funcione, es decir para poder que dos o más equipos se puedan conectar e intercambiar información debe haber dos componentes esenciales los cuales son:
1.	Nodos (genera el mensaje): Equipos, computadores, repetidores, impresoras entre otros.
2.	Enlaces (transmite el mensaje: Lo que permite unir nodos, pueden ser cables o señales.


El intercambio de información debe ser seguro, confiable y oportuno, sin embargo, hay tres problemas para que esto se dé:
1.	Que los dos equipos no estén en el mismo lugar
2.	Que los dos equipos no hablen el mismo idioma
3.	Que la información sea de naturaleza diversa
La solución a los problemas mencionados anteriormente son protocolos, modelos de referencia y diversas tecnologías de comunicaciones.

Hay dos categorías de redes:
1.	**Redes punto a punto:** En esta categoría de redes, todos los equipos son iguales, es decir no hay un administrador principal, sino que cada equipo es administrador de sí mismo, esto se da cuando la red es pequeña o no supera los 10 equipos, y no hay necesidad de mucha seguridad.
2.	**Redes basadas en servidor: **En esta categoría de redes, hay un equipo especializado encargado de prestar servicios a los demás en la red, puede tener miles de usuarios y es una red que es centralizada, lo cual facilita su administración, y mejorar la seguridad de la información.

**INTERREDES**

la interconectividad ha pasado por varias etapas.
Equipos asilados: satisface las necesidades de las personas
Equipos en red: Resuelve problemas de áreas funcionales
Red institucional: Resuelve problemas de la organización
Red de redes: Resuelve problemas de las organizaciones
surge el termino INTERNETWORKING, el cual permite conectar redes distintas.

**Redes basadas en niveles**
El proceso de intercambiar datos es complejo, por eso se ha dividido en diferentes tareas como reconocer los datos, dividirlos agregar información, poner los datos y enviarlos, sin embargo la estructura de la red se puede pensar como un conjunto de niveles que entre todos resuelven un problema , la idea es simplificar la red para facilitar su comprensión, proporcionar interfaces de la funciones de la red, tener métodos para predecir y controlar lo cambio en la red y brindar un lenguaje común para los fabricantes, usuarios y diseñadores.
La idea es que cada capa brinde servicios a las capas superiores.

**Modelo de referencia**
Es una herramienta conceptual o esquema que permite definir el alcance, la estructura y la arquitectura de un sistema, un modelo de referencia es una representación gráfica que define los niveles y la forma de interrelacionan los niveles, para lograr la correcta implementación del sistema.
Protocolos de comunicaciones
Un protocolo es un conjunto de reglas y procedimientos ya establecidos por una red para que se presente comunicación con otra.
Existen muchos protocolos con diversas tareas y propósitos, que poseen diferentes ventajas y desventajas
Los protocolos pueden funcionar en diversos niveles OSI y cada nivel establece que función debe cumplir el protocolo.
Pila de protocolos: cuando varios protocolos funcionan juntos.

Para transmitir los datos sobre una red, se debe dividir en pasos sistemáticos cada paso tiene sus protocolos, en el quipo emisor los pasos deben hacerse de arriba hacia abajo y en el receptor de abajo hacia arriba

**En el equipo emisor**:
Se divide los datos en paquetes más pequeños para ser manejados por el protocolo, y se agrega información de direccionamiento en los paquetes, y prepara los datos para su transmisión a través de a tarjeta de red. 

**En el equipo receptor:**
Se realizan los mismos pasos, pero en orden contrario, saca del cable los paquetes de datos, trae los paquetes de datos por la tarjeta de red y elimina de los paquetes de datos toda la información agregada por los emisores, copia los datos, y pasa los datos reagrupados en formato utilizable.
 Si dos equipos usan distintos protocolos no se podrán comunicar entre sí.
Colocación de niveles: esfuerzo de coordinación de protocolos.

**PILAS DE PROTOCOLOS**
Cada nivel tiene un protocolo distinto para manejar su proceso de comunicación. 
Los niveles de abajo especifican como los fabricantes conectan sus equipos entre si, mientras que los niveles de arriba define como dirigir las  sesiones de comunicaciones y la interpretación de aplicaciones

**PROTOCOLOS MAS IMPORTANTES:**
1.	Protocolos ISO
2.	Arquitectura de redes de sistemas
3.	DECnet de digital
4.	Netware de novell
5.	AppleTalk de apple
6.	Protocolos TCP/IP

**Tipos de niveles:**
1.	Nivel de aplicación
2.	Nivel de presentación 
3.	Nivel de sesión 
4.	Nivel de transporte
5.	Nivel de red
6.	Nivel de alcance
7.	Nivel físico

Modelo de referencia OSI se ha convertido en un estándar internacional para conectar una red, por su especificación de las diferentes capas y sus responsabilidades.

**Capas de red:** Cada capa es un nivel diferente de abstracción entre el lo físico como los cables y la información que se transmite, las capas solo se comunican con la inmediatamente de arriba y la de abajo

**IP:** fue un protocolo de desarrollo militar que permitía múltiples rutas
**Dirección IP:** es un numero de 4 bytes, cuando se transmiten datos el paquete contiene la dirección de destino y la dirección de dominio
**Nombre de dominio:** Nombre único que identifica a un sitio web
Puerto: es una interfaz que permite comunicarse con un programa a través de una red.

**BIBLIOGRAFÍA**
Arboleda, L.(2012). Programación en Red con Java
Harold, E (2004) Java network programming O´Reilly

