[Volver al sprint 2](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-2---Escalabilidad)

# Explicación del diseño

## Estilo Utilizado

<p style="text-align: justify;">Se implementó un balanceador de carga que conecta hacia dos clusters, cada uno de ellos contiene el servicio de autenticación y el objetivo es trabajar la concurrencia dividiendo las cargas entre los dos nodos.</p>

[[/images/sprint2/EstiloEscalabilidad.png|Estilo Escalabilidad]]

## Tácticas utilizadas

<p style="text-align:justify">Para reducir la contienda a través de la aplicación se colocó un servidor dedicado para el servicio de autenticación, esto con el fin de que las demás peticiones hacia el sistema no la afecten, ni la autenticación cause un cuello de botella para con los demás servicios. Adicional se replicaron los componentes de software de autenticación que todas las peticiones se distribuyan entre dos nodos.</p>

[[/images/sprint2/TacticaEscalabilidad.png|Táctica Escalabilidad]]

## Vistas y modelos

### Vista Funcional (Modelo D. componente)

<p style="text-align:justify">En este diagrama se puede observar que la petición del cliente para autenticarse llega al servicio de inicio de sesión, quién la dirige hacia el balanceador de carga, este distribuye las peticiones entre dos nodos que procesan la autenticación con el SSO y comparten una base de datos exclusiva para usuarios.</p>

[[/images/sprint2/DiagramaComponente.png|Diagrama Componente]]

### Vista de Información (Modelo D. Secuencia)

<p style="text-align:justify">En este diagrama se observa la secuencia que llevan las peticiones de autenticación, primero, el usuario solicita autenticarse a través de una petición, con esta, el sistema hace una petición POST al servidor de autenticación, quién le devuelve un token para que pueda solicitar acceso a los servicios del servidor de aplicaciones. Finalmente autentica al usuario y le permite e ingreso al sistema con los servicios que le conciernen.</p>

[[/images/sprint2/DiagramaInformacion.png|Diagrama Informacion]]

### Vista de Despliegue (Modelo D. Red)

<p style="text-align: justify;">En este diagrama se puede observar que la petición llega vía internet y por un router es redireccionada hacia el sistema, que utiliza el estándar Ethernet, y a través de la red LAN va hacia el balanceador de carga, este distribuye las peticiones entre dos servicios de autenticación que utilizan el SSO, CACHE y comparten una base de datos exclusiva para usuarios. 
Finalmente, una vez los servicios autentican al usuario envían la respuesta a otros servicios que se encargan de devolver la solicitud al balanceador de carga. Esto último para que no se produzcan colisión entre las solicitudes de nuevos usuarios y las respuestas que ya fueron procesadas.</p>

[[/images/sprint2/DiagramaRed.png|Diagrama Red]]

### Vista de Despliegue (Modelo D. Despliegue)

<p style="text-align:justify">Este modelo muestra que la autenticación tiene tres diferentes Nodos, en el primer nodo (servidor principal) se encuentra el servicio de inicio de sesión, quién envía la petición al nodo de procesamiento (servidor maestro), en este se encuentra un entorno de ejecución en dónde trabaja el balanceador de carga y los servicios KeyCloak (servicios de autenticación), y finalmente el nodo de procesamiento se conecta con un servidor de base de datos que usa POSTGRESQL DBMS, y almacena la información en un disco de estado solido con 1 TB de espacio.</p>

[[/images/sprint2/DiagramaDespliegue.png|Diagrama Despliegue]]

### Vista de Despliegue (Modelo D. Rendimiento)

<p style="text-align:justify">A continuación, se presenta el rendimiento del sistema en cada una de las pruebas de concurrencia, el mayor rendimiento se presenta con 12234 peticiones, durante 5 minutos, con un tiempo de respuesta de 2.35 segundos.</p>

[[/images/sprint2/DiagramaRendimiento.png|Diagrama Rendimiento]]