Lectura 2 redes
Modelo de referencia OSI

OSI (open systems interconnection) -> es un modelo de referencia para la interconexión de sistemas abiertos, fue publicado por ISO en 1984, se convirtió en un estándar internacional que sirve como guía para la conectividad en red, identifica capas involucradas en el sistema y la relación entre ellas
Tiene 7 niveles:
1.	Nivel de aplicación:  Es el que el usuario utiliza para interactuar con el software y hardware en la red, este se encarga de los servicios de red los cuales son:
•	Transferencia de archivos
•	Conexión remota a otros sistemas
•	Correo electrónico
2.	Nivel de presentación (6): es el traductor de red, este se encarga del formato con el cual los mensajes se intercambian en el proceso, desde el emisor el convierte el mensaje en un formato intermedio, luego desde el receptor el los convierte en un formato útil para el nivel de aplicación de ese equipo, asi el usuario no se da cuenta en las diferencias de longitud de palabra, distintos caracteres, o diferentes formas de representación de información 
Aquí se puede hacer la compresión de datos, para minimizar el número de datos que se deben transmitir. 
3.	Nivel de sesión: las sesiones se establecen cuando un equipo necesita recursos informáticos de otro, es una interfaz entre usuario y la red, gestionando la conexión de procesos remotos, además reconoce nombres y funciones para permitir que dos aplicaciones se conecten por la red.
Aquí también se lleva a cabo el control de dialogo, controlando que lado transmite cuándo y por cuanto tiempo transmite
4.	Nivel de transporte: Establece controla y libera las conexiones de transporte, la unidad de datos que manejan son los PAQUETES O SEGMENTOS, aquí se aísla las capas más altas de los detalles de la comunicación, proporciona un canal libre de errores, aquí se divide mensajes grandes en paquetes y estos se ponen en otro paquete mejorando la eficiencia sobre la red. También está presente en la solución de problemas con la transmisión y recepción de paquetes
El control de flujo: consiste en que los equipos transmitan la información a la misma velocidad, para que un equipo rápido no sature a un equipo más lento
5.	Nivel de red (3): se encarga del direccionamiento de mensajes y convierte las direcciones y nombre lógicos en direcciones físicas, define el enrutamiento desde el equipo de origen al destino, aquí la unidad de información que maneja son los datagramas, aquí las direcciones lógicas identifican un equipo en la red.
6.	Nivel de enlace (2): la unidad de transmisión que maneja son las tramas, y proporciona una transmisión libre de errores. En el emisor envía los datos desde el nivel de red al nivel físico, y en el receptor empaqueta los bits en tramas, este proporciona la transferencia sin errores de tramas de un equipo a otro, al enviar la trama se espera una confirmación del receptor, además hace supervisión física, corrige y retransmite.
TRAMA: estructura lógica que contiene datos
7.	Nivel físico (1):  crea el circuito físico para que la información se mueva a través de él, la unidad de información que maneja son bits, se encarga esencialmente de transmitir los bits de un equipo a otro, además se especifican características físicas, eléctricas y funcionales, descripción de cables y conectores número de pines o la técnica de transmisión

•	Los niveles inferiores definen el medio físico, como colocar los bits en las tarjetas de datos y el cable de red, mientras que los superiores definen como tienen acceso las aplicaciones a los servicios de comunicación.
•	Los niveles están separados por limites llamados interfaces, las peticiones pasan de un nivel a otro por medio de la interfaz
Relación entre los niveles del modelo OSI
Cada nivel interactúa directamente con el mismo nivel que se encuentra en otro equipo, así el nivel físico interactúa con el nivel físico que se encuentra en otro equipo y de la misma forma cada nivel, es una comunicación virtual entre niveles iguales.
Cada nivel tiene su propio formato de mensaje, que tiene los datos de nivel anterior más unos datos de control de cada nivel.
El emisor genera el mensaje, y cada vez que pasa de nivel se le agrega información de control para su correcta transmisión
En el receptor la información pasa por los mismos niveles, en orden inverso donde se lee la información, se desglosa y se pasa al siguiente nivel, cuando llega nivel de aplicación toda la información de control ya ha desaparecido.

PILA DE PROTOCOLOS TCP/IP
Definiciones:
1.	Es un grupo de protocolos, que sirve para comunicarse a través de cualquier grupo de redes interconectadas, sirven en redes LAN Y WAN
2.	Grupo de protocolos que permite que los computadores compartan recursos, sea porque estén en la misma red o en diferentes redes
3.	Permite conectar computador ores con distintos S.O y en diferentes redes.
4.	Permite intercambiar datos dos sistemas conectados a la misma intranet, pero que estén en diferentes redes físicas.

Lo importante es destacar que no es un protocolo si no un conjunto de protocolos, que trabajan en niveles y proporciona la comunicación en un entorno heterogéneo.

Cuando un conjunto de datos pasa de la aplicación hacia la tarjeta de red, pasa a través de sucesivos módulos de TCP/IP, en cada módulo se adiciona información requerida en el módulo TCP/IP equivalente en el otro extremo. Cuando estos llegan a la tarjeta de red se convierte en una trama ethernet normalizada. El software TCP/IP en el extremo receptor regenera los datos originales tomando la trama ethernet y pasándolas a través de la pila TCP/IP.
En ultimas lo que hace es convertir muchas redes pequeñas en una sola y proporcionar los servicios que las aplicaciones necesitan para comunicarse entre sí.
Modelo de datos TCP/IP tienen 3 agentes:
1.	Procesos
2.	Equipos
3.	Redes
Para transmitir un proceso a otro implica que primero se obtengan los datos del equipo en el cual reside el proceso y luego se pasan al proceso del nuevo equipo.
TCP/IP tiene 4 niveles principales:
1.	Nivel enlace: nivel de enlace de datos o nivel de interfaz de red, esta compuesto por la tarjeta de red del computador y el software para enlazar la tarjeta de red y el sistema operativo, el equipo que envía los datos proporciona la dirección del equipo de destino para que la red enrute los datos de manera apropiada.
2.	Nivel red: nivel de internet o interred, se encarga del movimiento de datos a través de la red, los protocolos de este nivel permiten que los datos se intercambien aun cuando los equipos están en diferentes lugares. Los protocolos principales de este nivel son:
Protocolo IP: provee funciones que permiten liberar un paquete de una fuente a un destino. Este protocolo es NOAC (no orientado a conexión) por lo tanto no se garantiza Control de flujo, control de secuencia y reconocimientos
Se transmiten datagramas IP a través de una red, y cumple con el enrutamiento, que hace es escoger el camino por el cual los datagramas pasan del emisor al receptor.
Protocolo ICMP: es un protocolo de soporte que utiliza IP para transmitir información de controly de errores en la transmisión de paquetes IP.  
3.	Nivel transporte:  se encarga de dar un flujo de datos entre dos equipos, brinda la confiabilidad de los datos entre equipos TCP/IP
Los protocolos de este nivel son:
Protocolo TCP:  provee comunicaciones confiables, es orientada a conexión, y sirve cuando se requiere un reconocimiento de datos recibidos.
Orientado a conexión: consiste en que debe hacerse una sesión antes de que los dispositivos intercambien datos, TCP utiliza el flujo de bytes, los datos son una secuencia de bytes 
Protocolo UDP: provee comunicación, pero no es orientada a conexión y no se garantiza la entrega de paquetes, este es NO confiable, no hay garantía de que lleguen ni que lleguen en orden.
4.	Nivel de aplicación:  en este nivel se hace el procesamiento final de datos, es decir lo que se desee realizar con ellos.
Los protocolos presentes en este nivel son:
1.	SMTP: para correo electrónico
2.	FTP: PROTOCOLO DE TRANFERENCIA DE ARCHIVOS, para intercambiar archivos entre equipos con TCP/IP
3.	SNMP: administración de redes
4.	TELNET: para login remoto

Los servicios de este nivel son, procesos DEMONIOS, son los que después de estar inicializados esperan a ser llamados para hacer una tarea específica, cuando se ejecuta hace su tarea y desaparece solo vuelve cuando se le invoca
Hay dos tipos de demonios:
1.	STAND ALONE: hace toda la tarea designada, el cual es invocado por el root como una tarea backgraund.
2.	SERVIDOR: divide la tarea en padre e hijo, el padre espera la solicitud, genera un hijo para que actué, después de la tarea el hijo muere, pero el padre sigue a la espera.
Protocolo Telnet:  convierte una máquina del usuario en una terminal de la maquina remota. 
Protocolo FTP: protocolo de transferencia de archivo, sus objetivos son:
•	Definir procedimientos para transferir archivos entre dos maquinas
•	Transferir datos de forma confiable y eficiente
•	Aísla al usuario de las variaciones en los sistemas de almacenamiento
Está relacionado con TCP Y UDP
