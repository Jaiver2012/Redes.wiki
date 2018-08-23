                                                       **Cliente / servidor**

Cuando se identifican los equipos en la red, hay formas de que estos intercambien información, esto se logra por los niveles de red y transporte (estos garantizan la ruta entre emisor y receptor), estos no se preocupa de los protocolos sino de como utilizarlos para establecer una conversación entre 2 o más equipos de red.

 El esquema más utilizado es **cliente/servidor**, donde un equipo cliente solicita un servicio y otro servidor lo proporciona

**¿Que es cliente / servidor?**

Es una arquitectura no un producto, nace en 1990. 

Cliente/servidor divide el procesamiento entre:
1. Cliente: equipo con interfaz gráfica (GUI)
2. Servidor: Donde esta la base de datos y las aplicaciónes.
3. Cliente/Servidor: Se conecta por una red (canal de comunicaciones)

**Servidor:** Equipos con más poder, para atender la solicitud (Provee)
**Cliente:** Equipo liviano solo hace solicitud (solicita)

**PROCESO CLIENTE:** Interactuan con el servidor, como un front-end y envía un mensaje al servidor con la solicitud, es un proceso activo, porque es el encargado de iniciar la ejecución de todo el proceso de prestación de servicio.
**Responsabilidades:**
1. Manejo de la interfaz de usuario
2. Validación de datos
3. Despacho de solicitud
4. interfaz usuario y aplicación
5. Manejo de recursos locales


**PROCESO SERVIDOR:** Es el proceso pasivo de comunicación, solo se ejecuta con respecto a una solicitud de un cliente, o que realice un proceso especifico con los datos enviados por el cliente, es un nodo que tenga uno o más recursos que pueden ser compartidos. 
Se ejecutan en background, sin necesidad de establecer contacto con el usuario, este establece unas interfaces para interactuar con otros procesos, debe ser capaz de manejar tareas concurrentemente.
**Responsabilidades:**
1.	Recepción de solicitudes
2.	Ejecución de solicitudes
3.	Despacho de solicitudes
4.	Manejo de la lógica común
5.	Back-end para tareas comunes de aplicaciones similares.

•	El servidor le evita a los clientes tener información almacenada localmente
Hay muchos tipos de servidores, dependiendo de la aplicación que le den puede ser: Servidor de impresión, Servidor de archivos, Servidor de bases de datos, groupware, web, entre otros


**TIPOS DE ARQUITECTURA CLIENTE/SERVIDOR**

**Arquitectura de 2 niveles:** En donde hay una comunicación directa entre proceso cliente y proceso servidor
3 componentes básicos de una aplicación: Presentación (por el cliente), procesamiento (entre cliente y servidor) y datos (se almacenan y acceden por el servidor); se dividen en 2 entidades software o niveles.
1.	Código cliente aplicación
2.	Servidor de base de datos 
Se usa en ambientes pequeños, por el buen desempeño, pero no se puede empezar a agregar usuarios al cliente porque se pueden saturar el servidor.

**Arquitectura de 3 niveles:** En esta arquitectura se introduce un agente adicional, entre el cliente y el servidor, la cual se divide en 3 capas:
1.	Capa de presentación
2.	Capa de funcionalidad
3.	Capa de lógica de datos

**Función de este agente:**
 
1.	Como monitor de transacciones limitando el nro de solicitudes simultaneas a un servidor
2.	Lleva solicitudes a un servidor
3.	Recolecta datos
4.	Retorna la respuesta al cliente

**Ventaja:** El cliente no debe entender el idioma del servidor, los cambios en back-end no afectan la presentación de los clientes

**Desventajas:** Se debe administrar el tráfico de red.
Arquitectura de N-niveles: En esta arquitectura los servicios que necesita el cliente no están en un solo servidor, sino en diferentes, los cuales se pueden contactar directamente por el cliente o por otro servidor que funciona como intermediario, el cual se convierte en cliente cuando hace de intermediario, se pueden manejar diversos niveles, aunque el usuario solo se conecta con un solo servidor.
Cada nivel aquí funciona como un cliente/Servidor de 2 niveles.

**Ventajas y desventajas de cliente/servidor**
**VENTAJAS:** 
1.	Sistema abierto: ofrece a las organizaciones la posibilidad sus procesos y datos por la red usando estaciones de trabajo y servidores
2.	Heterogeneidad: permite la selección y localización de recursos de computo
3.	Interoperabilidad los componentes clave cliente servidor trabajan juntos
4.	Escalabilidad: Cualquier elemento puede ser reemplazado cuando se necesite que crezca o disminuya.
5.	Adaptabilidad: puede incorporarse nueva tecnología
Desventajas:
1.	Tiene soluciones novedosas, pero no es la solución correcta para toda aplicación
2.	Permite crear rápidamente aplicaciones graficas con las necesidades cambiantes de los negocios.

**MECANISMOS INVOLUCRADOS EN LA INTERACCIÓN CLIENTE/SERVIDOR**
Para que interactúen el cliente y el servidor se debe conocer.
1.	Conocer la dirección IP del cliente y servidor, para que se intercambien mensajes
2.	Identificar a que proceso en específico que se identifica por un puerto.
3.	Definir la comunicación de be ser confiable, es decir si usar el protocolo TCP o UDP
4.	Si se va a utilizar un protocolo de comunicación continua y confiable, entonces establecer el canal de comunicaciones
5.	Definir cuantos clientes y servidores van a establecerse 

**¿Qué es un puerto?**

Un puerto es un numero entre 0 y 65.536, FTP es 21 y TELNET es 23, gracias a estos números se entrega el mensaje al proceso correcto, son como un enchufe.
Hay dos esquemas de asignación de puertos:
1.	Asignación universal: rango de números fijos de los procesos más utilizados, por ejemplo: TCP/IP reserva los primeros 1024 puertos para sus protocolos específicos, llamados “puertos bien conocidos” 
2.	Asignación dinámica: el emisor solicita al receptor un numero de puerto para hacer la comunicación deseada, y asigna puertos que no se estén utilizando a los procesos.

**¿Qué es un socket?**

Es un conector de red, es el extremo de un enlace de comunicación de 2 vías entre 2 programas. Se asocia con un numero de puerto, para que pueda identificar a donde se están enviando los datos.
Es como un conector eléctrico, no importa que cliente se conecte puede obtener los beneficios del socket siempre y cuando cumpla con las características y protocolo adecuado.
Una aplicación crea un socket cuando:
1.	Especifica la dirección IP
2.	El puerto que utilice
3.	Tipo de servicio (TCP o UDP)
La noción le permite a un computador atender diferentes clientes a la vez, además proporciona diferentes tipos de información,
Las aplicaciones cliente/servidor utiliza sockets a ambos lados de la comunicación
En el lado del servidor: se ejecuta en un computador especifico, tiene un socket enlazado a un puerto especifico, el servidor está escuchando en el socket hasta que el cliente haga la solicitud
En el lado del cliente: El cliente trata de reunirse con el servidor con el nombre del computador y el número del puerto, el cliente conoce el host de la máquina del servidor.
Si todo funciona bien se acepta la solicitud, y abre un nuevo socket para atender la solicitud del cliente y seguir escuchando otras solicitudes por el socket original, mientras que en el lado del cliente crea un socket, al cliente se le asigna un puerto local, en la máquina que se ejecuta. Ahora estos se comunican escribiendo o leyendo en sus respectivos sockets.

**SOCKETS**
**Sockets en Java**
Un objeto socket es la representación de una conexión de red TCP. Con es la clase un cliente puede establecer un canal de comunicación con un computador remoto.
Para comunicarse con un cliente remoto, el cliente primero crea un socket hacia ese equipo, lo cual crea un conexión TCP, se especifica el nombre, dirección del equipo y un nro de puerto entre 1 y 65.535, el servidor debe escuchar todo el tiempo el puerto especificado.
Java tiene dos tipos de sockets, para clientes en la clase Socket y para servidor en ServerSocket.
Socket: esconde detalle de implementación, los programas se comunican por la red, en forma independiente de la plataforma, diseñada para conectarse a un servidor, y permite el intercambio de información.
ServerSocket: implementa un socket en el servidor, y escucha a los clientes para dar el servicio especificado
Clase socket (Conectores TCP/IP para clientes)
Para conectarse a un host: Socket conexión= new Socket (Equipo, #puerto);
•	Estas conexiones se usan para contactar aplicaciones correspondientes a servicios estándar del sistema operativo del servidor

**Constructores**

cuando se crea un socket, crea una conexión a un computador y un puerto especifico. Debe haber un servidor escuchando en el puerto host, sino lanza una excepción.
1.	Sockect (String eq, int #Puerto) throws IOexception: crea un socket y lo conecta al puerto especificado del computador especificado
2.	Socket (InetAddress dirección, int #puerto): crea un socket y lo conecta al # de puerto y dirección especificados, la identidad del equipo se se especifica con un objeto de InetAddress .

**Métodos de instancia:** la clase socket proporciona métodos para establecer un flujo de datos entre cliente y servidor, para una conexión bidireccional. Los flujos en las comunicaciones en red deben ser con buffers para evitar demasiado tráfico en la misma
1.	InputStream getInputStream() throws IOException: Devuelve un flujo tipo inputStream, para comunicaciones basada en conexiones TCP. Los datos escritos en el servidor pueden ser leído por el cliente con este flujo de entrada, los datos escritos se segmentan en paquetes.
2.	OutputStream getOutputStream() throws IOException: Devuelve un OutputStream de comunicaciones basadas en una conexión TCP, todos los datos escritos hacia este flujo deben ser leídos por el servidor en el extremo remoto de la conexión 
3.	Void close()throws IOException: cierra el socket librando cualquier tipo de recursos de la red y del sistema que estén siendo utilizados. 
4.	InetAddress getInetAddress(): devuelve la dirección IP del equipo remoto al cual está conectado el socket
5.	Int getPort(): devuelve el número del puerto del equipo al cual está conectado el socket 
6.	InetAddress getLocalAddress(): devuelve la dirección local que está vinculado al socket.
7.	Int getLocalPort(): devuelve el número de puerto local el cual se encuentra unido el socket
8.	String toString(): devuelve una cadena con la información asociada al socket
**Excepciones**
•	IOException: error en la entrada o salida
•	SocketException: superclase de excepciones de sockets
•	BindException: no fue posible el enlace de la dirección o puerto al socket
•	ConnectException: la solicitud se rechazó porque no hay un servidor escuchando
•	NoRouteToHostException: cuando no se alcanza al equipo remoto, por problema en red o presencia de firewall
•	SecurityException: restringe la creación de socket
**Establecimiento de la conexión **
Primero debe crearse los sockets y luego utilizar getInputStream y getOutputStream para obtener los flujos con los cuales se comunica al servidor remoto, al finalizar el intercambio de datos se debe cerrar los flujos


