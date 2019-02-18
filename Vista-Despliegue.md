[Inicio](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki)

### Vista de Despliegue Sprint 1 (Modelo D. Red)

[[/images/sprint1/ModeloRed.png|Modelo Red]]

### Vista de Despliegue Sprint 2 (Modelo D. Red)

<p style="text-align: justify;">En este diagrama se puede observar que la petición llega vía internet y por un router es redireccionada hacia el sistema, que utiliza el estándar Ethernet, y a través de la red LAN va hacia el balanceador de carga, este distribuye las peticiones entre dos servicios de autenticación que utilizan el SSO, CACHE y comparten una base de datos exclusiva para usuarios. 
Finalmente, una vez los servicios autentican al usuario envían la respuesta a otros servicios que se encargan de devolver la solicitud al balanceador de carga. Esto último para que no se produzcan colisión entre las solicitudes de nuevos usuarios y las respuestas que ya fueron procesadas.</p>

[[/images/sprint2/DiagramaRed.png|Diagrama Red]]

### Vista de Despliegue Sprint 4 (Modelo D. Red)

[[/images/sprint4/DiagramaRed.jpg|Diagrama Red]]

## Modelo de despliegue Sprint 1

[[/images/sprint1/ModeloDespliegue.png|Modelo Despliegue]]

### Vista de Despliegue Sprint 2 (Modelo D. Despliegue) 

<p style="text-align:justify">Este modelo muestra que la autenticación tiene tres diferentes Nodos, en el primer nodo (servidor principal) se encuentra el servicio de inicio de sesión, quién envía la petición al nodo de procesamiento (servidor maestro), en este se encuentra un entorno de ejecución en dónde trabaja el balanceador de carga y los servicios KeyCloak (servicios de autenticación), y finalmente el nodo de procesamiento se conecta con un servidor de base de datos que usa POSTGRESQL DBMS, y almacena la información en un disco de estado solido con 1 TB de espacio.</p>

[[/images/sprint2/DiagramaDespliegue.png|Diagrama Despliegue]]

### Vista de Despliegue Sprint 3 (Modelo D. Despliegue) 

<p style="text-align:justify">En el diseño previo se contaba con un nodo de procesamiento encargado de manejar el almacenamiento en la base de datos. En contraste, se adiciona un balanceador de carga, cuya función es manejar el nodo de procesamiento ya existente y uno nuevo que se agrega con el fin de soportar el requerimiento de calidad de disponibilidad. A su vez, estos nodos de procesamiento se comunican a través de 4 instancias de CockroachBD a través de otro balanceador de carga y se almacena la información en un disco de estado solido con 1 TB de espacio.</p>

[[/images/sprint3/DiagramaDespliegue.png|Diagrama Despliegue]]

### Modelo de Rendimiento Sprint 2

<p style="text-align:justify">A continuación, se presenta el rendimiento del sistema en cada una de las pruebas de concurrencia, el mayor rendimiento se presenta con 12234 peticiones, durante 5 minutos, con un tiempo de respuesta de 2.35 segundos.</p>

[[/images/sprint2/DiagramaRendimiento.png|Diagrama Rendimiento]]