**Comparación entre modelos de regencia OSI y TCP/IP**
Ambos se basan en una pila de protocolos independientes, en donde la función de cada capa es similar. 

**Conceptos básicos para OSI:**
1.	Servicios: son los que cada capa desempeña para la que está arriba de esta, estos definen lo que hace la capa, no como acceden a esta, define la semántica de la capa.
2.	Interfaces: Indican a los procesos superiores como acceder a esta.
3.	Protocolos: la capa decide que protocolos va a usar.


TCP/IP no tiene una distinción clara entre servicios, protocolos e interfaces.
•	Los protocolos en OSI están ocultos de mejor forma que en TCP/IP
•	Los modelos OSI, se pueden reemplazar con facilidad a medida que la tecnología cambia.


OSI se ideo antes de que se inventaran lo protocolos, por lo tanto, no está orientado hacia un conjunto de protocolos específicos y los desarrolladores no supieron que funcionalidad debían colocar en cada capa.
Mientras que con TCP/IP sucede lo contrario, primero estaban los protocolos y luego sale el modelo como una descripción de los protocolos existentes. Por lo tanto, los protocolos encajaron bien en el modelo
Una diferencia clara entre estos modelos es el número de capa, OSI tiene 7 mientras que TCP/IP tiene 4, concuerdan en capas como red, transporte y aplicación, pero las demás difieren.
OSI soporta comunicación orientada a conexión y sin conexión en la capa de red, pero solo orientada a conexión en la capa de transporte, mientras que TCP/IP soporta solo la comunicación sin conexión en la capa de red, pero ambas en la de transporte.

**Una crítica al modelo y protocolos OSI**
 Ni OSI ni TCP/IP son perfectos, OSI iba a adueñarse del mundo, pero no sucedió por razones como:
1.	Mala sincronización
2.	Mala tecnología: Tanto el modelo como sus protocolos tienen fallas, los estándares eran difíciles de implementar e ineficientes en su operación 
3.	Malas implementaciones: Por la enorme complejidad del modelo, las implementaciones eran pesadas, enormes y lentas, por eso OSI se asoció con mala calidad. Mientras que TCP/IP eran bastantes buenas.
4.	Malas políticas

**Una crítica al modelo de referencia TCP/IP**

•	TCP/IP también tiene sus problemas, no aplican buenas prácticas de ingeniería de software y por eso no se diferencia con claridad los conceptos de servicios, interfaces y protocolos. Por eso TCP/IP no sirve de guía para implementar nuevas tecnologías, TCP/IP no es general.
•	La capa de enlace como tal no funciona como una capa, sino como una interfaz
•	No hay una distinción clara entre la capa física y la de enlace, siendo estas dos muy diferentes, la capa física se centra en las características de transmisión del cable de cobre, fibra óptica y comunicación inalámbrica, mientras que la de enlace es el manejo de las tramas de datos.
Unidades métricas.
Se utilizan metricas en vez de unidades inglesas (sistema furlong-stone-fortnight), los prefijo métricos se abrevian con base a sus primeras letras, y las mayores a 1 van en mayusculas(KB,MB, etc) menos kbps para kilobits/segundo. 
Mbps transmite 10 ^6 bits/segundo, “m” se utiliza para mili y “μ” para micro.
 



Pero para medir tamaños de memoria, disco, y bases, hay unos ligeros cambios:
1.	1 Kilo es 2^10 (1024) porque las memorias son siempre potencias de 2
2.	1 MB contiene 2^20 (1048576) bytes
3.	1 GB 2^30 (1073741824)
4.	1 TB 2^40 (1099511627776) 
