## ### ## # **Comprensión de los Elementos de la Red**

## **Router Inalámbrico (WRT300N Wireless Router)**  
El router inalámbrico es el núcleo de la red WLAN, responsable de enrutar el tráfico entre los dispositivos locales e Internet. Tiene dos direcciones IP: una para la red local (192.168.0.1) y otra para la red externa (208.67.220.1), actuando como intermediario entre ambas.[1] Proporciona conectividad inalámbrica para dispositivos móviles y conexión por cable para dispositivos como PC y laptops, lo que es típico en un hogar moderno.

**Dispositivos en la Red WLAN**  
Dispositivos como PC, laptop, tablet y smartphone tienen direcciones IP dinámicas. Se implemento DHCP con el fin de mejorar la escalabilidad de la red ya que esto permite una asignación de Ip mas eficiente. [2]

**Cable Modem (Cable Modem0)**  
El Cable Modem conecta la red local con el proveedor de servicios de Internet (ISP), convirtiendo las señales digitales del router en señales adecuadas para la transmisión a través de la red del ISP.[3]

**Cloud (Cloud0)**  
En esta simulación, el Cloud representa la conexión a Internet, enlazando la red doméstica con un servidor remoto, como el de DisneyPlus, simulando así el tráfico que pasaría por la red pública.

**Servidor (Server-PT)**  
El servidor está configurado para manejar:

- **DNS (Domain Name System):** Resuelve el dominio disneyplus.com en la dirección IP 208.67.220.220, facilitando que los dispositivos locales encuentren el servidor web.[4]

- **HTTP (Hypertext Transfer Protocol):** Proporciona contenido web a los dispositivos clientes cuando acceden a disneyplus.com.[4]

**Tipos de Redes**

- **LAN (Red de Área Local):**  
  Una LAN conecta dispositivos dentro de un área limitada, como un hogar. Todos los dispositivos en la red están conectados dentro de la misma LAN, lo que permite una comunicación rápida y eficiente. Facilita el compartir recursos como impresoras, archivos y la conexión a Internet.[4]

- **WLAN (Red de Área Local Inalámbrica):**  
  Una WLAN extiende los principios de una LAN pero sin cables, lo que es ideal para hogares con dispositivos móviles. Proporciona flexibilidad y movilidad, permitiendo el acceso a Internet desde cualquier lugar de la casa.[4]

- **WAN (Red de Área Amplia):**  
  Una WAN conecta múltiples redes LAN a través de grandes distancias. En la simulación, la WAN conecta la red local con el servidor de DisneyPlus a través del Cloud y el Cable Modem, permitiendo el acceso a recursos y servicios en Internet.[4]

**Topologías de Red**

- **Topología Estrella:**  
  En una topología estrella, todos los dispositivos están conectados a un punto central, generalmente un router inalámbrico. Los datos pasan por el router antes de llegar a su destino.[5]

  **Ventajas:**
  - Facilidad de administración: Un dispositivo con problemas no afecta a los demás.
  - Escalabilidad: Es fácil agregar más dispositivos.

  **Desventaja:**
  - Punto único de falla: Si el router falla, toda la red pierde conectividad.

  Otras topologías, como bus, anillo y malla, también existen, pero la topología estrella es la más práctica para un hogar debido a su simplicidad y eficiencia.

**Arquitecturas y Servicios**

- **DNS (Domain Name System):**  
  El DNS traduce nombres de dominio en direcciones IP, lo cual es esencial para la navegación web. En la implementación, el servidor DNS resuelve disneyplus.com a 208.67.220.220, permitiendo la conexión sin que el usuario necesite conocer la IP exacta.[6]

- **DHCP (Dynamic Host Configuration Protocol):**  
  El DHCP asigna direcciones IP dinámicamente, eliminando la necesidad de configurarlas manualmente. Esto es útil en redes más grandes o con dispositivos que se conectan y desconectan con frecuencia. Implementar DHCP mejora la escalabilidad y la gestión de la red.[4]

- **Arquitectura Cliente-Servidor:**  
  En un modelo cliente-servidor, los dispositivos del hogar actúan como clientes que solicitan recursos (como contenido de DisneyPlus) desde un servidor central. Este modelo centraliza la gestión de recursos y permite a los clientes acceder sin necesidad de almacenar grandes cantidades de datos localmente.[7]

**Protocolos y Modelos**

- **TCP/IP (Protocolo de Control de Transmisión/Protocolo de Internet):**  
  El conjunto de protocolos TCP/IP permite la comunicación en redes como Internet. TCP garantiza la transmisión fiable de datos, mientras que IP se encarga de enrutar los datos. Juntos, aseguran la correcta transmisión de datos entre el cliente y el servidor, como en el caso de DisneyPlus.[8]

- **Modelo OSI (Open Systems Interconnection):**  
  El modelo OSI describe las funciones de una red en capas[9]:

  - **Capa Física:** Conexiones físicas y medios de transmisión.
  - **Capa de Enlace de Datos:** Transmisión de datos entre dos nodos conectados.
  - **Capa de Red (IP):** Maneja direcciones IP.
  - **Capa de Transporte (TCP):** Asegura la transmisión confiable de datos.
  - **Capa de Aplicación (HTTP):** Maneja los servicios de red utilizados por los usuarios finales.

**Recomendaciones Adicionales**

- **Seguridad:** Implementar cifrado WPA2 en el router inalámbrico para proteger la WLAN.
- **Monitoreo de Red:** Utilizar herramientas de monitoreo de tráfico para asegurar un rendimiento óptimo de la red.

____
1. A. R. Márquez Mendoza, "Elementos de red para sistemas de comunicación inalámbrica," Universidad Autónoma del Estado de Quintana Roo, Chetumal, México, Jul. 2022. [En línea]. Disponible: https://risisbi.uqroo.mx/bitstream/handle/20.500.12249/3234/TK5103.2.2022-3234.pdf?sequence=3. [Accedido: Ago. 19, 2024].
2. "La importancia de las conexiones WLAN en las empresas," Alestra. [En línea]. Disponible: https://www.alestra.mx/blog/la-importancia-de-las-conexiones-wlan-en-las-empresas. [Accedido: Ago. 19, 2024].
3. "¿Qué es un módem?" Profesional Review, 27-Ene-2019. [En línea]. Disponible: https://www.profesionalreview.com/2019/01/27/modem-que-es/. [Accedido: Ago. 19, 2024].
4. E. Ariganello, Redes Cisco: Guía de estudio para la certificación CCNA 200-301. Madrid, España: Editorial Ra-Ma, 2020.
5. "Red en estrella," Topologías de Red. [En línea]. Disponible: https://topologiasdered.com/red-en-estrella/. [Accedido: Ago. 19, 2024].
6. "Cómo traducir la dirección IP de un servidor DNS," Citrix. [En línea]. Disponible: https://docs.netscaler.com/es-es/citrix-adc/current-release/load-balancing/load-balancing-manage-large-scale-deployment/translate-ip-address-of-dns-server.html. [Accedido: Ago. 19, 2024].
7. "Todo sobre la arquitectura cliente-servidor," Arsys. [En línea]. Disponible: https://www.arsys.es/blog/todo-sobre-la-arquitectura-cliente-servidor. [Accedido: Ago. 19, 2024].
8. "¿Qué son y para qué sirven los protocolos TCP/IP?" IT Masters Mag. [En línea]. Disponible: https://www.itmastersmag.com/noticias-analisis/que-son-y-para-que-sirven-los-protocolos-tcp-ip/. [Accedido: Ago. 19, 2024].
9. "¿Qué es el modelo OSI?" AWS. [En línea]. Disponible: https://aws.amazon.com/es/what-is/osi-model/. [Accedido: Ago. 19, 2024].

