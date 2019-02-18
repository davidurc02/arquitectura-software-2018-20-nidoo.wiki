**[Volver al sprint 3](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-3---Disponibilidad)**

# Experimento de Disponibilidad
<p align="justify">Antes de describir el desarrollo del experimento, es importante recordar que las tácticas utilizadas para esta parte del proyecto fueron:</p>

> Utilizar hardware con alta disponibilidad, clusters y balanceadores de carga 

> Seleccionar hardware tolerante a fallas con Redundancia

> Log de Transacciones.

> Aplicar soluciones de disponibilidad de software (Monitoreo).

> Identificar soluciones de backup y recuperación de desastres.

> Diseñar para fallar (Recordar la falla).

## Diseño del experimento

<p align=justify>
Para la experimentación del sprint 3 se estructuró una prueba que permitiera la creación de parqueaderos con una información básica articulando tres componentes: 
</p>

1. La aplicación desarrollada para crear los parqueaderos
2. El Single Sign On (<strong><a href="https://www.keycloak.org/" target="_blank">Keycloak</a></strong>) implementado anteriormente para garantizar los controles de acceso respectivos.
3. La base de datos SQL distribuida mediante la implementación de <strong><a href="https://www.cockroachlabs.com/" target="_blank">CockroachDB</a></strong>.

<p align=justify>
Tomando como referencia las tacticas anteriormente listadas y con el propósito de garantizar el atributo de Disponibilidad se concibió el contexto necesario para instalar CockroachDb y verificar, como punto de sensibilidad, que nuestra arquitectura puede soportar toda la transaccionalidad de la aplicación usando un sistema de bases de datos SQL con un modelo de replicación diferente a los tradicionales: el modelo <strong>Multi-Activo</strong>.
</p>

### Título del experimento
> Disponibilidad del sistema utilizando CockroachDB como sistema de base de datos SQL distribuido para el soporte de la carga transaccional y persistencia de datos.

### Propósito

<p align=justify>
El objetivo de este experimento fue satisfacer el <a href="https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/ASR" target="_blank"><strong>ASR D5</strong></a> implementando un sistema de base de datos distribuido que garantice transacciones <a href="https://searchsqlserver.techtarget.com/definition/ACID" target="_blank"><strong>ACID</strong></a> altamente consistentes y proporciones un API SQL familiar para estructurar, manipular y consultar datos.
</p>

Validar el estilo y las tacticas en este punto de sensibilidad requirió:

1. **SSO en modo Cluster***
2. **CockroachDB en modo Cluster***
3. **[Aplicación de Pruebas](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/tree/master/Disponibilidad)***
>'*' En la sección Recursos Requeridos se describen detalladamente estos elementos

En este punto, creemos importante mencionar un par de aspectos teóricos que fundamentan la configuración de CockroachDB. CockroachDB tiene su propio modelo de disponibilidad denominado **Multi-Activo**.

El modelo **Multi-Activo** establece que se debe tener al menos 3 nodos, cada uno de ellos pudiendo realizar lecturas y escrituras de cualquier dato en el cluster sin generar conflictos. La tecnología principal detrás del este modelo de disponibilidad es un algoritmo de concenso llamado [**RAFT**](https://www.cockroachlabs.com/docs/stable/architecture/replication-layer.html#raft) para controlar la replicación. Los algoritmos de consenso aseguran que un quorum de nodos partipantes acuerden el estado de un dato. Para el caso de CockroachDB RAFT asegura que una mayoría de la replica de los datos son exactamente iguales. 

En términos generales la disponibilidad Multi-Activa proporciona la consistencia de la replicación síncrona con un nivel de disponibilidad casi cercana a la replicación asíncrona.

Otro aspecto a tener en cuenta es que el número de fallas dentro de un cluster está estimado por la siguiente fórmula y el despeje respectivo de la variable F:

>N = 2F + 1, F = (N-1)/2 

Donde N es el número de Nodos del cluster, y F es el número de fallas. Si tenemos en cuenta esta relación entre el número de nodos y las fallas podemos deducir que para una configuración mínima permitida de 3 nodos solo 1 puede fallar.

### Resultados esperados
<p align=justify>
Se esperaba que el sistema pudiese garantizar el registro de sitios de parqueo el 96% de las veces.					
</p>

### Recursos requeridos
<p align=justify>
Durante el experimento se configuraron dos clusteres de pruebas diferentes, uno para el SSO y el otro para CockroachDB. Para la ejecución de Keycloak implementamos:
</p>

* Cluster **[Kubernetes](https://kubernetes.io/)** creado en las cuatro máquinas virtuales proporcionadas por la Universidad de los Andes.
* Administrador de paquetes Kubernetes **[HELM](https://helm.sh/)**.
* Sistema de Volúmenes Persistentes (PVs) basados en el sistema de archivos **[GlusterFS](https://www.gluster.org/)**.
* Un despliegue de **[Postgres](https://github.com/helm/charts/tree/master/stable/postgresql)** de única instancia usando un volumen persistente sobre Kubernetes.
* Un despliegue de Keycloak en modo cluster sobre Kubernetes usando dos instancias.

<p align=justify>
En el caso del cluster para CockroachDB, la solución no se desplegó sobre Kubernetes, aunque factible, sino que se configuró directamente sobre las cuatro máquinas suministradas por la Universidad de los Andes para el curso con el objeto de aprovechar la capacidad de cómputo en forma directa (desestimando una capa extra de virtualización).
</p>

<p align=justify>
La aplicación que se desarrolló para este experimento se implementó en Java  (utilizando el framework <a href="https://spring.io/" target="_blank"><strong>Spring</strong></a>) buscaba conectarse al keycloak, generar un token de acceso y presentar dos páginas con el propósito de:
</p>

* Presentar un formulario básico para la creación de un parqueadero.
* Listar los parqueaderos creados describiendo sus propiedades relevantes.

<p align="justify">La siguiente imagen ilustra el despliegue del cluster realizado para Keycloak:</p>

[[/images/sprint2/kubernetes.png||alt=Kubernetes]]

<p align="justify">En cuanto a CockroachDB, la siguiente imagen ilustra el despliegue de los nodos que se configuraron:
</p>

[[/images/sprint3/Exp-S3-1.png||alt=CockroachDB]]

Finalmente, las vistas de la aplicación lucen de esta manera:

[[/images/sprint3/Exp-S3-2.4.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-2.5.jpeg||alt=HappyApps]]

### Esfuerzo estimado
<p align=justify>
En el esfuerzo estimado para lograr el experimento fue de aproximadamente 48 horas por parte de todos los miembros del grupo. Este tiempo estuvo orientado a:</p>

* Construir el Cluster para CockroachDB
* Diseñar e implementar la Aplicación
* Ejecutar la integración de los componentes
* Documentar los resultados

### Resultados

EL siguiente video ilustra la puesta en marcha de todo la solución integrando la aplicación, Keycloak y CockroachDB:

[![Sprint 3](https://img.youtube.com/vi/z5mCVrBVmAI/0.jpg)](https://www.youtube.com/watch?v=z5mCVrBVmAI)

<p align=justify>como se puede observar en las pruebas, un nodo fue tumbado forzadamente para verificar el comportamiento de disponibilidad de nuestra arquitectura y efectivamente cockroach detectó la falla y siguió trabajando con otros nodos sin ningún inconveniente, con información en tiempo real y haciéndolo transparente para el usuario. Con lo anterior también se comprobó que los balanceadores de carga funcionan correctamente, el hardware es tolerante a fallas con redundancia y el software esta diseñado para fallar, porque siguió trabajando pese a la caida y luego cuando se recuperó el nodo el cluster se encargó de replicar la información.</p>

A través de la herramienta [happyapps.io](https://www.happyapps.io/) pudimos evidenciar que la disponibilidad se garantiza en el 100% de las veces:

[[/images/sprint3/Exp-S3-2.1.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-2.2.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-2.3.jpeg||alt=HappyApps]]

<p align=justify>Otra prueba realizada para concluir que cockroach cumple con las tácticas, fue: ingresar al dashboard que nos brinda este conjunto de base de datos y monitorear el estado de cada nodo y ver en tiempo real lo que acontece con cada uno de ellos y la capacidad que tienen para trabajar.
</p>

<p align=justify>A continuación se muestran algunas de las metricas más relevantes del dashboard de CockroachDB:</p>

[[/images/sprint3/Exp-S3-3.1.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-3.2.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-3.3.jpeg||alt=HappyApps]]

Por lo anterior se concluye que los resultados fueron satisfactorios y las decisiones de arquitectura se van a dejar como están para garantizar la disponibilidad. 

### Conclusiones

<p align=justify>En las pruebas se logró determinar que al incluir cockroach en nuestra arquitectura se cumple a cabalidad con todas las tácticas propuestas, esto a excepción del log de transacciones, puesto que los logs que tiene cockroach no servirían para restaurar información en caso de que la base de datos se caiga; pero, esto no es redundante debido a que se logró comprobar que cockroach crea varios nodos espejo que sirven de backup.</p>

### Acciones a seguir
El ASR de disponibilidad ha sido cumplido satisfactoriamente y por ende se dejará la arquitectura como fue definida. 