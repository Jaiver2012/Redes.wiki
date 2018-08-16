

**Direcciones IP**
Instalar todos los dispositivos físicos, protocolos y aplicaciones es solo el primer paso del proceso de comunicación. 
El segundo problema es garantizar la adecuada comunicación de cada equipo presente en esta hay que identificar todos los equipos presentes. Porque cuando un equipo quiere enviar algo a otro equipo debe saber quién es este y viceversa, para lograr estos surge la dirección IP.

**Dirección IP:** permite identificar de manera única cada equipo que está en la red y también permite localizarlo dentro de esta red.
Una vez se identifica el emisor y receptor, se debe determinar en qué forma se van a enviar los mensajes, y que ruta deben seguir, ya que estos equipos pueden estar en la misma red o en distintas, y sabiendo que hay diversos caminos entre ambos.
Proceso de enrutamiento: consiste en definir por qué camino se van a comunicar dos equipos, para lograr el proceso de enrutamiento, se debe utilizar protocolos de red, como IP  para enviar datagramas.
La clase InetAddress, se utiliza para todo el manejo de las direcciones IP.

**DIRECCIONAMIENTO EN INTERNET**
La dirección de internet, conocida como numero IP o dirección IP, es única en el mundo y sirve para identificar un equipo en la red. Este numero IP tener un formato uniforme.

**Cada dirección IP define:**
1.	La identificación de la red: define a los sistemas que están ubicados en el mismo segmento físico
2.	La identificación del host dentro de la misma: identifica el servidor o enrutador dentro del segmento
               Dirección IP = f(Red,Host)
-	El protocolo IP V4 es la mas usada en las organizaciones, LA IP tiene 32 bits, que se distribuyen en octetos, cada octeto tiene su equivalente decimal que es un numero entre 0 y 255 y se separa por puntos, lo cual se llama “notación por punto” EJ: 200.3.192.127


**Clases de direcciones IP**
-	**Esquema de direccionamiento classful:** Era el esquema sobre el cual estaba basado el manejo de direcciones IP años atrás, el cual agrupaba las direcciones en 5 clases, donde la parte que identificaba la red y la que identificaba los host eran de tamaño fijo, pero por el crecimiento de internet queda obsoleto, y se hace el cambio a Esquema de direccionamiento Classless donde ya no manejan tamaño fijos en las porciones de red y de host en las direcciones IP, si no que se utiliza un prefijo de red.
**Prefijo de red:** permite identificar cuantos bits de la dirección corresponden  a la identificación de la red.

Direcciones classful
Se divide en 2 partes:
1.	Una define cuales bits identifican la red
2.	La otra define cuales bits identifican el equipo en la red.
Mascara de red: para identificar cuales equipos se encuentran dentro de la misma red, es un numero IP donde todos donde todos los bits de la red se ponen en uno.

-	Hay 5 clases definidas para direcciones IP, en donde las más utilizadas son la A, B,C y la C Y D solo en casos especiales:
1.	Direcciones de clase A (prefijo/8):
-	 se utiliza para redes con un número muy grande de hosts. 
-	Permite definir 126 redes(2^7 -2 ). Se quitan 2 redes las cuales son 0.0.0.0, que es la ruta por defecto y 127.0.0.0 que se reserva para el uso del loopback
-	En representación binaria su primer bit es 0, los siete sgtes identifican la red y los veinticuatro restantes identifican el host
-	En representación decimal, el primer segmento se representa por un numero entre 1 y 126
2.	Direcciones clase B (prefijo/16)
-	Se utilizan en redes medianas, se pueden direccionar un máximo de 65.534(2^16 -2) equipos.
-	La capacidad de este bloque de direcciones es (2^30) que es un 25% del total del direccionamiento de IPV4. Permite definir 16.384 redes.
-	En representación binaria, los dos primero bits de este tipo son 1 y 0, los siguientes 14 identifican la red y los 16 restantes identifican el host.
-	En notación decimal, el primer segmento está representado por un numero entre 128 y 191
3.	Direcciones clase C (prefijo/24)
-	Se utiliza para redes LAN pequeñas, tiene un máximo de 254(2^8-2) equipos.
-	La capacidad de este bloque corresponde al 12.5% del total de espacio de direccionamiento de IPV4. Permite definir 2.097.152 redes
-	En representación binaria, los 3 primeros bits son uno, uno y cero (110). Los siguientes 21 bits identifican la red y los 8 restantes identifican al host.
-	En su notación decimal, el primer segmento esta entre 192 y 223.
        Es el más utilizado actualmente.

4.	Direcciones de clase D:
Sus 4 primero bits son 1110 y se utilizan para comunicaciones multicast, que consiste en enviar un mensaje desde un host hacia un grupo de host de la red, con una dirección que los identifica como grupo.
5.	Direcciones clase E:
Sus primeros 4 bits son 1111 y su fin es netamente experimentales, no para uso general.


**LIMITACIONES DE DIRECCIONAMIENTO**

En un principio se pensó que el espacio de direcciones era aparentemente ilimitado y se asignaron estos recursos deliberadamente provocando que quedaran mal repartidos, en cuanto se decidió estandarizar el espacio de direcciones a 32 bits provoco que solo se tuvieran 4.294.967.296 direcciones IP disponibles, este espacio está mal repartido y es limitado para el # de redes existentes. Para soportar un espacio de direcciones ligeramente más grande, sería un incremento exponencial en el número de direcciones, eliminando la escasez actual.
Medidas para manejar el problema de escasez:
1.	Crear un sub-espacio de direcciones IP
2.	Classless Interdomain Routing (CIDR)
3.	Direccionamiento privado y Traductor de direcciones de red(NAT)
4.	IPV6
Estas medidas origino el cambio a Classless
Direcciones Classles
Aquí no se habla de campo de red y campo de subred, sino solo del prefijo de red y campo de host, no se habla de mascara de subred sino de longitud de prefijo o mascara de prefijo.

**Dirección de loopback**
La mayoría de implementaciones TCP/IP soportan un tipo de interfaz llamada Interfaz de loopback, esta se encuentra en un bloque reservado entre 127.0.0.0 y  127.255.255.254, aunque son una convención, la mayoría utilizan 127.0.0.1 para esta interfaz, la cual se llama localhost. Un datagrama enviado a la dirección loopback no llega a la red física, solo es para comprobar el funcionamiento de IP en un equipo local.
DNS: DOMAIN NAME SYSTEM

Surge la necesidad de tener la dirección de todos los equipos existentes en internet, y para que las personas lo pudieran recordar más fácil la identificación de cada uno de los sitios, inicialmente se utilizó hosts.txt donde se guardaba la lista con la correspondencia IP del equipo y poder distinguirlo.
Esto funciono con pocos equipos, pero con el crecimiento se presentaron inconvenientes:
-	El archivo se volvió muy grande
-	Era necesario actualizarlo más de una vez al día
-	Era difícil controlar que un equipo tuviera el mismo nombre en toda la red
Por eso se creó DNS
**¿QUÉ ES EL DNS?**
 El sistema de nombres de dominios(DNS) se creo en 1984.
Permite a los usuarios usar nombres jerárquicos sencillos para comunicarse con otros equipos, en vez de memorizar y usar sus direcciones IP
Aplicaciones como browser, servidores de web, FTP y telnet utilizan DNS.
Es una base de datos distribuida que proporciona un sistema jerarquico de nombres para identificar equipos en internet.

**¿CÓMO TRABAJA DNS?**
El DNS utiliza 3 componentes principales:
1.	Resolutores
2.	Servidores de nombres
3.	Espacio de nombres de dominios: el DNS es un árbol, donde cada dominio es un nodo, tiene un nombre y puede tener subdominios. El nombre del dominio identifica la posición dentro de la base de datos, en relación con su dominio padre. Icesi.edu->subdominio: Icesi, y dominio padre->edu.
Un cliente DNS o resolver, envía peticiones a un servidor de nombres. El servidor devuelve la información solicitada, dirige la solicitud a otro servidor de nombres, o devuelve un mensaje de error si la petición no puede ser resuelta.

DNS RESOLVER ->Aplicación->transporte->red->enlace
Name server->aplicación->transporte->red->enlace
¿Cómo mantener la base de datos de DNS? R// no hay quien haga seguimiento a esto, la responsabilidad es local, por eso cada organización tiene su servidor DNS.

Las direcciones de internet y los nombre asociados a ellas se encuentran organizados jerárquicamente en una serie de servidores, así un equipo puede conocer directamente la relación entre una IP y su nombre, bien sea por si mismo o preguntando a algún servidor cercano, para otro nombres tendría que pedirle información a un servidor DNS local, si ese servidor no la conoce tiene que ir a un sitio remoto, y asi hasta llegar al servidor raíz llamado internic

**Nombres de dominios**
cada dominio tiene un nombre y puede tener subdominios.
Cada subdominio debe tener un nombre único dentro de su dominio padre, lo cual asegura que se único dentro del espacio de nombres del DNS

Los nombres del dominio DNS tiene su ruta de ubicación en el árbol, empiza por el monbre del nodo, hasta la raíz la cual se representa por un punto, este punto final puede o no especificarse, estos nombres se conocen como Full Qualified Domain Names EJ: ICESI.EDU.CO.
Estructura básica de un nombre DNS: nombreComputador.DominioDNS

**JERARQUIA DNS**
1.	DOMINIO RAIZ(ROOT): Es el nodo origen de toda la jerquia DNS, antes lo manejaba EE.UU y ahora el consorcio InterNIC
2.	DOMINIO DE ALTO NIVEL: agrupan las organizaciones dependiendo el tipo de servicios que ofrecen, los mas utilizados: .com, .net.org,.gov,.edu,.mil
.com, .net y .org-> los administran “network solutions”
en este nivel están: .co, .us, .ca, .es
cuando una empresa obtiene un DNS, su nombre queda en alguno de estos TLD(top level domain)

**MANEJO DE DIRECCIONES IP Y NOMBRES DNS CON JAVA:** CLASE INETADDRESS
Esta clase encapsula direcciones IP y nombre de dominio DNS de estas direcciones. 
Proporciona un acceso neutro a las direcciones IP, lo que significa que quien utiliza un objeto de esta clase solo debe saber que ese objeto hace referencia a la ubicación de un objeto dentro de la red.
La ventaja de usar esta clase es que encapsula la estructura interna de las direcciones IP, por lo que no se debe preocupar si es classful o classless, o si es IPV4 O IPV6, porque eso corresponde a la clase interna del API DE JAVA
Esta clase no permite acceder al contenido existente en tal equipo.

**FACTORY METHODS(CONSTRUCTORES)**
Las instancias de la clase InetAddress no se crea con los constructores de la clase, sino utilizando los Factory methods disponibles de la clase.

“métodos de fabrica”-> son métodos estáticos, que devuelven una instancia de esa clase.
Los siguientes métodos devuelven una instancia de la clase
1.	Static InetAddress getLocalHost() throws UnknownHostException-> devuelve un objeto correspondiente a la maquina local, o simplemente la dirección loopback 127.0.0.1
2.	Static InetAddress getByName(String host) throws UnknownHostException-> devuelve un objeto para el host especificado. El hostpuede especificarse por su nombre o dirección IP 
3.	Static inetaddress[] getAllByName(string host) throws UnknownHostException-> devuelve el arreglo de objetos correspondiente a cada dirección IP conocidas por el nombre host especificado.

**INSTROSPECCION: METODOS DE INSTANCIA**
Esta clase tiene métodos no estáticos, que se pueden utilizar sobre los objetos devueltos por los métodos que se acaban de mencionar:
1.	Byte[] getAdrress(): devuelve un arreglo de bytes correspondientes a la dirección IP representada por el objeto InetAddress, en IPV4 son solo 4 bytes
2.	String getHotName(): devuelve el nombre del host representado por el objeto InetAddress. Si este no se conoce se busca con el DNS.
3.	String getHostAddress(): devuelve la dirección IP del host del objeto como una cadena
4.	Boolean isMulticastAddress(): permite conocer si representa una dirección IP multicast clase D.
5.	String toString(): devuelve la cadena que tiene el nombre del nodo y la dirección IP.
6.	Boolean equals(Object other): devuelve true si el objeto sobre el que se invoca tiene la misma dirección IP que el especificado por parámetro
**Excepciones**
1.	unknwnHostException: indica que el ost no pudo identificarse satisfactoriamente.
2.	securityExceeption: se lanza si el security manager no permite una operación especifica

