[Volver al sprint 3](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-3---Escalabilidad)

# ASR considerandos durante este sprint
* [ASR-D5 - Registro de sitios de parqueo](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/10?milestone=206062)

Como oferente cuando seleccione la opción de ofrecer espacios de parqueo a Nidoo dado que el sistema opera normalmente quiero este registre mis sitios de parqueo para que sean utilizados por sus usuarios, el sistema debe responder el 96 % de las veces.
## Estilos y Tácticas de arquitectura utilizadas  
Para aplicar las tácticas de disponibilidad nos vamos a enfocar en el manejo de bases de datos, esto con Cockroach DB, un conjunto de bases de datos que prestan servicios en la nube, el objetivo de estos servicios cloud es brindar servidores de bases de datos que nos permitan aplicar las siguientes tácticas:

-	Seleccionar hardware tolerante a fallas con Redundancia AcGva (hot spare)
 [[/images/sprint3/VistaArqHardwareToleranteFallas.png|Hardware tolerante a fallas]]

Cockroach permite replicar cada uno de los nodos en dónde se encuentra nuestra base de datos y los maneja a través de un balanceador de carga, de tal manera que, si falla algún nodo o algún componente de hardware, el sistema Cookroach va a dirigir la petición a otro nodo que se encuentre en buen estado para garantizar la disponibilidad del sistema. La redundancia que utilizar esta plataforma es Activa (hot spare).

-	Utilizar hardware con alta disponibilidad, clusters y balanceadores de carga
 [[/images/sprint3/VistaArqHardwareAltaDisponibilidad.png|Hardware de alta disponibilidad]]
 
En cuanto a los balanceadores de carga, seguimos utilizando el balanceador de carga que se planteó en el experimento de escalabilidad para el ASR de autenticación. Adicional, Cockroach utilizar balanceadores de carga para trabajar diferentes nodos y de esta manera garantizar la disponibilidad del sistema.

-	Log de Transacciones
 [[/images/sprint3/VistaArqLogTransacciones.png|Log de transacciones]]
 
Cockroach tiene sistemas de logs que registran los movimientos que se ejecutan en la base de datos y brinda un Dashboard para visualizar estas transacciones, en caso de una falla critica que genere la pérdida de datos, este log nos permitirá reconstruir información, aunque esta plataforma tiene otras estrategias de backup para recuperación de desastres.

-	Aplicar soluciones de disponibilidad de software (Monitoreo)
Cockroach tiene un Dashboard de monitoreo que permite verificar el estado y la capacidad de cada nodo, con esto se puede proyectar que cantidad de usuarios los recargará para saber cuándo es necesario aumentar los nodos, o en caso dado, saber cuál fue la causa de una falla.

-	Diseñar para fallar (Recordar la falla)
 [[/images/sprint3/VistaArqDisenarParaFallar.png|Diseñas para fallar]]
 
Cockroach registra los movimientos de la base de datos y en caso de falla recupera el sistema en el último punto que estaba trabajando.
-	Identificar soluciones de backup y recuperación de desastres
 [[/images/sprint3/VistaArqIdentificarSolucionesBackup.png|Identificar soluciones de backup y recuperación de desastres]]
 
Cockroach tiene la posibilidad de replicar diferentes nodos y ubicarlos en datacenter que se encuentran en diferentes países o ciudades, esto permite que, si algún nodo falla o pierde toda la información, Cockroach puede restaurarla y seguir trabajando a partir de otros nodos espejo.

### Vista de Despliegue (Modelo D. Despliegue)

<p style="text-align:justify">En el diseño previo se contaba con un nodo de procesamiento encargado de manejar el almacenamiento en la base de datos. En contraste, se adiciona un balanceador de carga, cuya función es manejar el nodo de procesamiento ya existente y uno nuevo que se agrega con el fin de soportar el requerimiento de calidad de disponibilidad. A su vez, estos nodos de procesamiento se comunican a través de 4 instancias de CockroachBD a través de otro balanceador de carga y se almacena la información en un disco de estado solido con 1 TB de espacio.</p>

[[/images/sprint3/DiagramaDespliegue.png|Diagrama Despliegue]]