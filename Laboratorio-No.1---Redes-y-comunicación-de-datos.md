# **Simulación de una red de comunicación de datos básica**

## **Introducción**
¿Cómo se establece una red de comunicación de datos que permita a una familia navegar por una página web desde su casa, desde sus dispositivos personales?
El objetivo de esta wiki es exponer de forma minuciosa los componentes y el funcionamiento de una red básica hecha mediante el software de simulación de redes Cisco Packet Tracer, con el fin de ilustrar las interacciones cotidianas cliente-servidor de una forma clara y precisa. 
En el escenario final de la práctica comprenderemos cómo nuestros dispositivos electrónicos pueden conectarse a una red y establecer comunicación con un servidor. Hay que recordar que esta simulación no es una representación total de la realidad, en cambio, nos ayudaremos de suposiciones (Aunque pocas) para comprender mejor el funcionamiento de la red.
Nota: Para esta práctica se ha omitido el uso de la disposición física de Cisco Packet Tracer, nos centraremos únicamente en la disposición lógica.

## **Red**

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Red.png)

### **Tipo de red:**
Demos un vistazo a un escenario real: Normalmente, cuando navegamos por una red, nos encontramos muy lejos de los servidores que alojan los programas de usuario. La interacción cliente-servidor puede ocurrir en todo tipo de red, pero es común que se presente en las redes más extensas: Redes de área amplia (WAN) e internet, la cual sabemos que es la red principal a nivel mundial (Unión de múltiples subredes). 
Redes WAN (Wide Area Network): Este tipo de redes abarcan una extensa área geográfica, por lo general países o un continente. internet, siendo más En general, las interacciones que ocurren en la internet 
En este escenario, acercándonos a la realidad, esta red podría ser parte de una red de área extensa o simplemente de la internet, puesto que el servidor podría ubicarse en una ciudad, un país o un continente distinto al del cliente.

### **Hardware de red:**
Esta red simulada está compuesta por siete tipos de elementos de red distintos:
1. Servidor: El servidor es un elemento físico presente en una red de comunicación de datos, en la que funcionan uno o más programas de usuario (Software), además de su sistema operativo. Fundamentalmente, todos los ordenadores pueden usarse como servidores haciendo uso del software requerido. En esta simulación, el servidor se conecta a una nube mediante un cable directo, este es un cable de alambre de cobre de par trenzado para uso en red LAN (Local Area Network).

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Server.png)

2. Nube: La nube en Packet Tracer representa toda una red que no necesariamente se encuentra bajo nuestro control, como una red ISP (Internet Service Provider). Este elemento se usa para representar cualquier tecnología adicional diferente de Ethernet o serial. Para que esta nube transfiera información de una conexión a otra, hay que establecer circuitos virtuales permanentes, de manera que estos aseguren que el tráfico fluya correctamente por la red. En la red simulada, la nube se conecta al cable módem mediante un cable de tipo coaxial: Cable con dos conductores en un mismo eje (Un cilindro exterior en forma de malla metálica trenzada y un núcleo de cobre que transporta la información). 

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Cloud.png)

3. Cable módem: El cable módem transfiere la información mediante líneas de televisión por cable locales, cambiando entre señales analógicas y digitales. Este tipo de módem, junto a los de tecnología DSL (Digital Subscriber Line), son los dos tipos principales de acceso a internet de banda ancha. Este cable módem en particular, ofrece velocidades de transferencia de datos entre 1,5 y 2,5 Mbps, aunque la tasa de bits de un servicio de cable módem varía entre 2 y 100 Mbps o más. En esta simulación, el cable módem se conecta al enrutador familiar mediante un cable directo, este es un cable de alambre de cobre de par trenzado para uso en red LAN (Local Area Network).

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Cable%20m%C3%B3dem.png)

4. Router inalámbrico: Estos son los dispositivos físicos que los proveedores de servicios de internet distribuyen para que el usuario final pueda conectarse a la red de internet por cable o xDSL (x Digital Subscriber Line). Este enrutador Wi-Fi mezcla las funciones de red de un enrutador y un punto de acceso inalámbrico.

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Router.png)

5. Computadora personal: Es común que en un hogar haya una computadora de escritorio; las computadoras más recientes pueden incluir tarjetas Wi-Fi para permitir una conexión a internet con transmisión inalámbrica, pero la mayoría de estas usa una conexión por cable para entrar a la internet. Este es el único dispositivo conectado vía cable, los otros dispositivos de la red familiar establecen una conexión inalámbrica. En nuestra red simulada, la computadora personal se conecta al enrutador mediante un cable directo, este es un cable de alambre de cobre de par trenzado para uso en red LAN (Local Area Network).

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/PC.png)

6. Computadoras portátiles: Este tipo de ordenadores generalmente integran una tarjeta Wi-Fi capaz de mantener una conexión a internet de forma inalámbrica. Para esta simulación usamos dos computadoras de este tipo.

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Laptop.png)

7. Teléfonos inteligentes: Estos dispositivos compactos son un “ordenador de bolsillo” e integran tecnologías capaces de intercambiar información sin necesidad de cables, por medio de transmisión de señales. Para esta simulación usamos tres dispositivos de este tipo.

![](https://github.com/mvntillv/networking-lab1/blob/main/Media/Smartphone.png)

### **Topología**:
La topología lógica de una red define la manera como se conectan los elementos al medio de transmisión. Cuando se habla de topología de red, principalmente se refiere a tres tipos: Topología en bus, anillo y estrella, aunque también existen topologías híbridas (Combinaciones de topologías) u otras de tipo más complejo. 
Esta red es una combinación de distintas topologías: Primero, identificamos la topología de la subred familiar (Dispositivos personales a enrutador), la cuál es de tipo estrella, pues cada dispositivo, por separado, se conecta a un punto central (Enrutador de casa). 
Por último, podríamos afirmar que nuestra red simulada representa una parte muy pequeña de una red mucho más grande y compleja (Internet), por lo que debemos hablar de la topología de malla: Esta se efectúa mediante redes WAN (Wide Area Network) y contiene múltiples caminos; si uno de estos caminos falla, o está congestionado por el tráfico, la información puede tomar un rumbo distinto para llegar al mismo destino. El ejemplo más general de este tipo de red es la internet, donde comúnmente se usan enrutadores para interconectar redes separadas.

### **Arquitectura:**
Desde un punto de vista tipológico, la arquitectura es respectivamente calificada como LAN (Local Area Network), MAN (Metropolitan Area Network) y WAN (Wide Area Network). La red simulada en este proyecto es de corto alcance, para el uso de una pequeña familia mientras están en su hogar por lo que es de tipo LAN.

### **Modelo:**
El modelo usado en la red simulada es el OSI, este modelo es un conjunto de protocolos que controla la comunicación entre los sistemas de la red. Consiste en dividir el sistema en 7 capas abstractas, cada una con una función específica y con comunicación entre la capa anterior y posterior a ella.
- La capa 7 es responsable de los protocolos y la manipulación de datos de los que depende el software para presentar datos significativos al usuario.
- La capa 6 está encargada de la traducción, el cifrado y la compresión de los datos, lo que hace que los datos se preparen para su consumo por las aplicaciones.
- La capa 5 es la responsable de la apertura y cierre de comunicaciones entre dos dispositivos, se asegura de que la sesión permanezca abierta hasta que se transfieran todos los dato, y así mismo que se cierre a tiempo para no desperdiciar recursos.
- La capa 4 es la responsable de las comunicaciones de extremo a extremo entre dos dispositivos y así mismo  es también la responsable del control de flujo y del control de errores entre redes (lo que no es necesario en este proyecto).
- La capa 3 normalmente es la responsable de posibilitar las transferencias de datos entre dos redes diferentes, mas en este caso al estar usando una única red esta capa del modelo osi no es necesaria.
- La capa 2 cumple la misma función que la 3, pero entre dispositivos de la misma red, rompiendo los paquetes de la capa de red en trozos más pequeños, y también controla errores como la capa de transporte pero dentro de la misma red.
- La capa 1 es la capa física formada por cables y donde los datos se convierten en una secuencia de bits.

### **Protocolos:**
1. Ethernet: Es una tecnología que nació hace varias décadas y que vincula software o hardware entre sí, mediante cables de redes LAN. De esta manera ethernet permite el intercambio de datos entre terminales.
2. DSL: Es una tecnología de módem que utiliza las líneas telefónicas existentes para transportar datos de gran ancho de banda, como multimedia y video, a los suscriptores del servicio. DSL proporciona acceso dedicado a la red pública punto a punto.
3. PPP: El protocolo punto a punto admite la transmisión de paquetes de red a través de un enlace serial punto a punto mediante la especificación de mecanismos de tramas para encapsular protocolos de red.
4. PPPoE: Es un protocolo de capa de enlace que encapsula tramas de PPP en tramas Ethernet. PPPoE permite que varios hosts en una Ethernet se conecten a un servidor de acceso remoto de banda ancha.
5. IPv4: El protocolo de internet usa direcciones de 32 bits con hasta 12 caracteres en cuatro bloques de tres caracteres cada uno, como 155.193.142.131. El DNS los convierte en nombres de dominio.
6. DHCP: El protocolo de configuración dinámica de host es un protocolo cliente-servidor que proporciona automáticamente un host de IP, con su dirección IP y otra información, como la máscara de subred y la puerta de enlace predeterminada.
7. DNS: El sistema de nombres de dominio, convierte las direcciones IP (Lectura de máquina) a nombres de dominio más fáciles de memorizar.

## **Conclusiones**
-Se logró simular exitosamente una red tipo LAN que permite al router de la familia conectarse al servidor de la pagina www.cisco.com.
-Se logró simular una red con topología de estrella siendo el router el nodo central, por lo que cualquier dispositivo que la familia quiera usar se puede conectar al router y acceder así mismo a la pagina www.cisco.com.

## **Referencias**

Íñigo Griera, J. (2013) Estructura de redes de computadores. Barcelona: Editorial UOC.

Berná Galiano, J. A., Pérez Polo, M., & Crespo Martínez, L. M. (2002). Redes de computadores para ingenieros en informática. Digitalia.

Tanenbaum AS, Wetherall DJ. Redes de Computadoras. Quinta edición.; 2012.

Cisco, “Academia de Networking de Cisco Systems: Guía del primer año CCNA 1 y 2”. 3º Edición. Cisco Press, Madrid, 2008.