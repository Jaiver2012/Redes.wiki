**CLASE SERVERSOCKET (TCP/IP PARA SERVIDORES)**

La clase serverSockect se utiliza para crear servidores que escuchan las solicitudes locales como remotas.
Esta actua bajo el esquema de un super demonio, es decir escuchas las solicitudes por un puerto, pero abre puertos adicionales para atender a los clientes mientras sigue escuchando solicitudes por el primer puerto.

**CONSTRUCTORES**

Cuando se crea un serverSocket debe especificar número de puerto y establecer una cola de solicitudes, la longitud de esta le indica al sistema cuantas conexiones pueden quedar pendientes antes de que se rechacen, por defecto son 50
1.	serverSocket(int puerto): crea un conector de servidor en el puerto especificado
2.	serverSocket(int puerto, int lonCola): crea un conector de servidor en el puerto especificado, con la longitud de cola especificada
3.	serverSocket(int puer, int lonCo, InetAddress dir): crea un conector de servidor en el puerto especificad con la longitud especificada y con una interfaz de red con la dirección especificada

**MÉTODOS DE INSTANCIA**

1.	Socket accept(): bloquea la ejecución del servidor y espera la solicitud de un cliente devuelve un socket que es para la comunicación con el cliente. Luego el serverSocket queda libre para ejecutar el método accept()
2.	Void close(): libera cualquier tipo de recursos de la red
3.	InetAddress getInetAddres(): devuelve la dirección IP a la que esta conectado el serverSocket
4.	Int getLocalPort(): devuelve el numero de puerto local a la que está unido el serverSocket
5.	String toString(): devuelve la cadena de información asociada al serverSocket

**ESTABLECIMIENTO DE LA CONEXIÓN **

Para aceptar las solicitudes de los clientes, primero se establece el número de puerto por el cual el servidor va a escuchar, si no se hace no escucha las solicitudes de la red.
Instrucción: ServerSocket conexiónSer= new ServerSocket(8000);
Despues de enlazar el puerto, se puede escuchar las conexiones utilizando el método accept()
Instrucción: Sockect unSoc= conexionServidor.accept();
Después de esto se puede abrir flujos de lectura o escritura.
APLICACIONES CLIENTE SERVIDOR UTILIZANDO LAS CLASES SOCKET Y SERVERSOCKET

Para establecer la comunicación cliente servidor se necesita 2 partes:
1.**	Un servidor: **
-	Que establece un puerto para atender
-	Emplea el método accept() para escuchar
-	Crea los flujos de entrada y salida que sirven como canal de comunicaciones del servidor 
2.	**Cliente:**
-	Crea un socket asociado el servidor y al puerto de servicio
-	Crea flujos de entrada y salida que funcionan como canal de comunicaciones
-	Envía al servidor los datos que necesite para procesar solicitudes
-	Recibir la respuesta del servidor

