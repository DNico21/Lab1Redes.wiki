## Introducción
Describe el escenario y el objetivo principal de tu solución. Puedes incluir algo como:

"Este proyecto busca proporcionar una solución de red que permita a la familia Pérez navegar en disneyplus.com utilizando sus dispositivos personales, conectados a una red configurada en Cisco Packet Tracer."

## Elementos de la Red 
### PC (PC-PT):

 * **Función:** Computador al router inalámbrico para tener conexión a internet y a su vez al servidor.

 * **Conexión:** El computador esta conectado por medio de cable ethernet al enrutador inalámbrico para tener acceso a internet.

 * **Configuración:** La asignación de las ips al computador se hicieron por DHCP.

### Enrutador Inalámbrico (WRT300N):

* **Función:** Administra la red doméstica, proporcionando conexiones tanto cableadas como inalámbricas.

* **Configuración:** DHCP habilitado para distribuir direcciones IP automáticamente.

* **Protocolo utilizado:** TCP/IP.

### Módem por Cable (Cable-Modem-PT):

* **Función:** Proporciona el enlace entre la red doméstica y el proveedor de servicios de Internet (ISP).******

* **Conexión:** Conectado al enrutador y a la nube de Internet.******

### Cloud-PT (Nube de Internet):

* **Función:** Representa la conexión a Internet y facilita la comunicación entre la red doméstica y el servidor web externo a otro lado del mundo, representando así una red estilo WAN.

### Servidor (Server-PT):

* **Función:** Simula un servidor web que aloja DisneyPlus.

* **Configuración:** Se le asigno las ip de forma estatica y se configuro el servicio DNS para hostear la pagina de Disney plus.

## Tipos de Redes

### Red de Área Local (LAN):

* **Descripción:** El diseño de la red SOHO que hicimos para la casa de la familia Perez es una red LAN que se conecta por medio de internet al servidor creando una red WAN.

* **Protocolo:** TCP/IP, DHCP para la asignación de IP.

* **LAN y WLAN:** La red LAN en nuestra red es un simple diseño SOHO que tiene un router inalámbrico, un computador conectado por cable ethernet y un portátil conectado inalámbricamente, este es un diseño simple que asemeja muchas redes LAN domesticas en cualquier casa. La red WAN como tal ya incluye el servidor y como este por medio de internet puede llegar a dar los servicios de la pagina de Disney plus a cualquier casa, creando así esta red cliente-servidor.

* **WAN:** Explicación de la Red de Área Amplia y su relevancia para la solución.

* **Redes SOHO (Small Office/Home Office):** Explicación del concepto de SOHO y cómo se implementa en el hogar de Fernando Pérez.

### Red de Área Amplia (WAN):

* **Descripción:** La conexión entre el módem y la nube de Internet representa la WAN, que conecta la red doméstica con el ISP y, a su vez, con el servidor web.

## Topología de Red

### Topología Estrella:

* **Descripción:** La red doméstica sigue una topología de estrella, donde todos los dispositivos se conectan al enrutador como punto central.

* **Ventajas:** Fácil de implementar, permite una comunicación eficiente y evita la saturación de la red.

## Arquitecturas y Servicios

### Arquitectura Cliente-Servidor:

* **Descripción:** La red sigue una arquitectura cliente-servidor, donde los dispositivos cliente (PCs y teléfonos) se conectan al servidor DisneyPlus para acceder al contenido.

### Servicio DNS:

* **Descripción:** El servidor DNS traduce el dominio disneyplus.com a una dirección IP, lo que permite que los dispositivos accedan al contenido del sitio web.

### Servicio DHCP:

* **Descripción:** El enrutador inalámbrico distribuye direcciones IP a los dispositivos de manera automática.

## Protocolos y Modelos

### Protocolo TCP/IP:

* **Descripción:** El protocolo TCP/IP se utiliza para garantizar la transmisión fiable de datos entre los dispositivos de la red y el servidor DisneyPlus.

### Modelo OSI:

* **Descripción:** El modelo OSI ayuda a estructurar y entender el proceso de comunicación de datos en la red. Se destacan las capas de red, transporte y aplicación en esta configuración.

## Pruebas y Validación

* **Pruebas Realizadas:** Para rectificar que nuestros equipos de la red de la casa Pérez pueda conectarse con el servidor web de disney plus usamos la función "Desktop" y "web browsing" de cisco para ingresar al url de la pagina, esta pagina era muy simple y solo tenia una palabra que decía "Bienvenido" si al ingresar a la pagina aparecía esta palabra habríamos logrado la conexión exitosa entre el cliente y el servidor.

* **Resultados de las Pruebas:** Después de hacer las pruebas en ambos equipos obtuvimos resultados exitosos, se pudo lograr la conexión con la pagina de Disney plus tanto en el pc como en la laptop.

* **Solución de Problemas:** Los principales problemas que tuvimos fue mas que todo la configuración de ips estáticas en el servidor y como estas afectaban las de los equipos.

## Desafíos Encontrados

"Descripción de cualquier problema técnico o de configuración que enfrentaron durante el desarrollo de la red. Soluciones implementadas para superar estos desafíos."

## Colaboración y Trabajo en Equipo

* **Roles y Responsabilidades:** Descripción de los roles de cada miembro del equipo.

* **Actas de Reuniones:** Resumen de las reuniones del equipo, incluyendo decisiones clave.

## Conclusiones

"Resumen de cómo la solución desarrollada cumple con los requisitos del desafío. Comentarios sobre la estabilidad y seguridad de la red."

## Referencias

* "Computer Networking: A Top-Down Approach" de James F. Kurose y Keith W. Ross – Excelente referencia para comprender los principios de las redes.

* "Cisco Networking All-in-One For Dummies" de Edward Tetz – Guía completa para configuraciones en CISCO.

* Recursos en Línea:

* Cisco Networking Academy – Cursos y materiales educativos gratuitos sobre redes.

* RFC 1180: TCP/IP Tutorial – Guía fundamental sobre TCP/IP.

* CISCO Packet Tracer Official Guide – Documentación oficial sobre el uso de Packet Tracer.

## Anexos

* Capturas de pantalla de la simulación en Cisco Packet Tracer.

* Enlaces al repositorio de Bitbucket o Github.

* Video de presentación de la solución.