**[Volver al Sprint 2](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-2---Escalabilidad)**

# Experimento de Escalabilidad
<p align="justify">Antes de describir el desarrollo del experimento, es importante recordar que la táctica utilizada para esta parte del proyecto fue:</p>

> [Reducir la contienda a través de la replicación](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-2---Vistas-de-Arquitectura#t%C3%A1cticas-utilizadas), aplicando el estilo de arquitectura "Load   Balancer   +   Stateless   nodes   +   Scalable   Storage"

## Diseño del experimento

<p align=justify>
Para la experimentación del sprint 2 se estructuró una prueba que permitiera analizar la respuesta del Single Sign On implementado (<strong><a href="https://www.keycloak.org/" target="_blank">Keycloak</a></strong>) bajo condiciones de "estrés". Haciendo uso de <strong><a href="https://loader.io/" target="_blank">Loader.io</a></strong> y <strong><a href="https://gatling.io/" target="_blank">Gatling</a></strong> como herramientas de pruebas de rendimiento se buscó:
</p>

1. Simular un número considerable de usuarios interactuando con Keycloak.
2. Recolectar los tiempos de respuesta del SSO ante un gran volumen de peticiones simultáneas en una cantidad de tiempo predeterminado.
3. Generar reportes de los resultados obtenidos. 

<p align=justify>Teniendo en cuenta que el atributo de calidad que se estudió en el punto de sensibilidad fue Escalabilidad, el experimento se configuró de la siguiente manera:</p>

* 229 peticiones por segundo durante 1 minuto.
* 2634 peticiones por segundo durante 1 minuto.
* 12234 peticiones por segundo durante 1 minuto.
* 12988 peticiones por segundo durante 1 minuto.

### Título del experimento
> Escalabilidad en el uso de Keycloak (Single Sign On) para procedimientos de autorización y control de acceso por parte de los usuarios.

### Propósito

> **Antecedentes:**
La carga de trabajo que venía soportando el sistema de autenticación era de 50 peticiones por segundo con un tiempo de respuesta mayor ([14 segundos](http://bit.ly/2PKlGyU)) al que se encuentra en el [ASR L1](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/ASR) . El sistema cumplía con este requerimiento arquitecturalmente significativo siempre y cuando se hicieran solo [10 peticiones](http://bit.ly/2PRJ7WQ) por segundo. 

El objetivo de este experimento fue satisfacer el [ASR E5](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/ASR) escalando la carga de trabajo durante 1 minuto a mínimo 1320 peticiones por segundo (tercera parte de los 4000 usuarios que espera tener Nidoo) con un tiempo de respuesta menor a 5 segundos.

Validar el estilo y la tactica en este punto de sensibilidad requirió:

1. **SSO en modo Cluster***
2. **Aplicación de Pruebas***
>'*' En la sección Recursos Requeridos se describen detalladamente estos elementos

### Resultados esperados
<p align=justify>
Se esperaba que el sistema pudiese autenticar y/o autorizar cada usuario en un lapso máximo de 5 segundos.					
</p>

### Recursos requeridos
<p align=justify>
Durante el experimento se configuraron dos ambientes de pruebas diferentes, uno por cada herramienta utilizada. Para la prueba con <strong><a href="https://loader.io/" target="_blank">Loader.io</a></strong> se utilizó:
</p>				

* Herramienta de pruebas Web Loader.io
* Servidor Windows 2012 R2
* Cluster Keycloak Virtualizado (2 nodos virtuales separados)
* Balanceador de Carga Integrado en Keycloak con soporte de Caché Infinispan (<a href="https://www.keycloak.org/docs/latest/server_installation/index.html#_clustering"><strong>Ver detalles</strong></a>)
* IP Pública 

En cuanto a la prueba con <strong><a href="https://gatling.io/" target="_blank">Gatling</a></strong> se diseño un ambiente en el cual se hizo uso de:

* Un Cluster **[Kubernetes](https://kubernetes.io/)** creado en las cuatro máquinas virtuales proporcionadas por la Universidad de los Andes.
* Administrador de paquetes Kubernetes **[HELM](https://helm.sh/)**.
* Sistema de Volúmenes Persistentes (PVs) basados en el sistema de archivos **[GlusterFS](https://www.gluster.org/)**.
* Un despliegue de **[Postgres](https://github.com/helm/charts/tree/master/stable/postgresql)** de única instancia usando un volumen persistente sobre Kubernetes.
* Un despliegue de Keycloak en modo cluster sobre Kubernetes usando dos instancias.
* **[Aplicación*](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/tree/master/Escalabilidad)** desarrollada en Scala implementando Gatling con el objeto de ejecutar las pruebas. Es importante indicar que esta prueba se basó en el trabajo denominado **keycloak-benchmark** de **[Radim Vansa](https://github.com/rvansa/keycloak-benchmark)**.

 >'*' La aplicación de pruebas genera diversas tareas en el SSO:
 * Crear un **[Realm](https://www.keycloak.org/docs/latest/server_admin/index.html#_create-realm)** predeterminado (json) para la prueba vía Interfaz de Linea de Comandos.
 * Cargar un número predeterminado de usuarios
 * Generar solicitudes automáticas para desarrollar tareas administrativas (crear usuarios adicionales, resetear contraseñas, buscar usuarios por id y eliminar usuarios) y tareas de usuarios convencionales (autenticarse, fallar un acceso y cerrar sesión).

<p align="justify">La siguiente imagen ilustra el despliegue del cluster realizado para la prueba con Gatling:</p>
[[/images/sprint2/kubernetes.png||alt=Kubernetes]]

### Elementos de arquitectura involucrados
<p align=justify>
Para lograr la validación del experimento se implementó el estilo "Load Balancer + Shared Nothing Units" y la táctica "Reducir la contienda a través de la replicación".
</p>

### Esfuerzo estimado
<p align=justify>
En el esfuerzo estimado para lograr el experimento fue de aproximadamente 36 horas por parte de todos los miembros del grupo. Este tiempo estuvo orientado a:</p>

* Construir el Cluster (Ediciones Windows y Linux)
* Diseñar e implementar las Aplicaciones de Pruebas
* Ejecutar el plan de pruebas
* Documentar los resultados

### Resultados
> ***Recordatorio***: el resultado de la prueba de latencia (Sprint 1) que se llevó a cabo durante 20 minutos con la constante de 50 usuarios realizando la acción de inicio de sesión con el intervalo de 1 segundo entre cada solicitud, comprueba que el servicio cumple con las exigencias del requerimiento arquitecturalmente significativo. El tiempo de respuesta promedio del servicio fue de 93,39 ms mientras que el requerimiento actual describe que este valor debe ser menor a 5 segundos.						

Dado que los resultados de la prueba se pueden ver en contexto y mediante una interfaz gráfica de usuario que permite la interactividad, a continuación se comparten los enlaces a los dos reportes más relevantes:

* ***[Reporte 1](http://190.27.246.243:81/r1/index.html)***
* ***[Reporte 2](http://190.27.246.243:81/r2/index.html)***

A continuación se presentan algunos de los hechos más destacados en las pruebas realizadas.

### Login, 229 peticiones/s

#### Resumen Global de la Prueba
[[/images/sprint2/Experimento-229-008LoginGeneral.png|Experimento-229-008LoginGeneral]]
#### Distribución de tiempos de respuesta
[[/images/sprint2/Experimento-229-009LoginResponseTimeDistribution.png|Experimento-229-009LoginResponseTimeDistribution]]
#### Usuarios activos durante la simulación
[[/images/sprint2/Experimento-229-010LoginResponseTimePercentilesOverTime.png|Experimento-229-010LoginResponseTimePercentilesOverTime]]
#### Percentiles de tiempo de respuesta
[[/images/sprint2/Experimento-229-011LoginLatencyPercentilesOverTime.png|Experimento-229-011LoginLatencyPercentilesOverTime]]
#### Número de peticiones por segundo
[[/images/sprint2/Experimento-229-012LoginNumberOfRequestsPerSecond.png|Experimento-229-012LoginNumberOfRequestsPerSecond]]
#### Número de respuestas por segundo
[[/images/sprint2/Experimento-229-013LoginNumerOfResponsesPerSecond.png|Experimento-229-013LoginNumerOfResponsesPerSecond]]

### Login, 2634 peticiones/s
#### Resumen Global de la Prueba
[[/images/sprint2/Experimento-2634-008LoginGeneral.png|Experimento-2634-008LoginGeneral]]
#### Distribución de tiempos de respuesta
[[/images/sprint2/Experimento-2634-009LoginResponseTimeDistribution.png|Experimento-2634-009LoginResponseTimeDistribution]]
#### Usuarios activos durante la simulación
[[/images/sprint2/Experimento-2634-010LoginResponseTimePercentilesOverTime.png|Experimento-2634-010LoginResponseTimePercentilesOverTime]]
#### Percentiles de tiempo de respuesta
[[/images/sprint2/Experimento-2634-011LoginLatencyPercentilesOverTime.png|Experimento-2634-011LoginLatencyPercentilesOverTime]]
#### Número de peticiones por segundo
[[/images/sprint2/Experimento-2634-012LoginNumberOfRequestsPerSecond.png|Experimento-2634-012LoginNumberOfRequestsPerSecond]]
#### Número de respuestas por segundo
[[/images/sprint2/Experimento-2634-013LoginNumerOfResponsesPerSecond.png|Experimento-2634-013LoginNumerOfResponsesPerSecond]]

### Login, 12988 peticiones/s
> Se lleva a cabo la simulación aumentando progresivamente el número de usuarios activos hasta un valor de 3.069 durante el tiempo de la prueba, lo que implica una cantidad de 16.336 llamados al servicio de los cuales 16.334 fueron procesados de manera correcta y 2 de manera incorrecta. El tiempo promedio de respuesta del servicio es de 2285ms y se obtiene el valor más elevado de 11690ms en la creación de usuarios.

#### Resumen Global de la Prueba
[[/images/sprint2/Experimento-12988-008LoginGeneral.png|Experimento-12988-008LoginGeneral]]
#### Distribución de tiempos de respuesta
[[/images/sprint2/Experimento-12988-009LoginResponseTimeDistribution.png|Experimento-12988-009LoginResponseTimeDistribution]]
#### Usuarios activos durante la simulación
[[/images/sprint2/Experimento-12988-010LoginResponseTimePercentilesOverTime.png|Experimento-12988-010LoginResponseTimePercentilesOverTime]]
#### Percentiles de tiempo de respuesta
[[/images/sprint2/Experimento-12988-011LoginLatencyPercentilesOverTime.png|Experimento-12988-011LoginLatencyPercentilesOverTime]]
#### Número de peticiones por segundo
[[/images/sprint2/Experimento-12988-012LoginNumberOfRequestsPerSecond.png|Experimento-12988-012LoginNumberOfRequestsPerSecond]]
#### Número de respuestas por segundo
[[/images/sprint2/Experimento-12988-013LoginNumerOfResponsesPerSecond.png|Experimento-12988-013LoginNumerOfResponsesPerSecond]]

#### Conclusión
Una vez se implementaron el estilo [Load Balancer + Shared Nothing Units](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-2---Vistas-de-Arquitectura#estilo-utilizado) y la táctica [Reducir la contienda a través de la replicación](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-2---Vistas-de-Arquitectura#t%C3%A1cticas-utilizadas) con 2 unidades de procesamiento, se observa, en las pruebas, que el [ASR-E5](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/ASR) ha sido cumplido, el sistema escala, durante 5 minuto, a 12988 peticiones por segundo con un tiempo de respuesta de 2.3 segundos. Por esto, se concluye que la decisiones tomadas son correctas y el sistema quedará con el estilo y la táctica planteada.

A continuación se visualizan las pruebas realizadas:

* 229 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de 0.05 segundos y una tasa de error de 0.0 % [Resumen caso](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Experimento-Sprint-2#resumen-global-de-la-prueba).
* 2634 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de 0.2 segundos y una tasa de error de 0.0 % [Resumen caso](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Experimento-Sprint-2#resumen-global-de-la-prueba-1).
* 12988 peticiones por segundo, durante 1 minuto, con un tiempo de respuesta de 2.3 segundos y una tasa de error de 2 peticiones [Resumen caso](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Experimento-Sprint-2#resumen-global-de-la-prueba-2).

No obstante, y aunque las pruebas presentan resultados satisfactorios, se podría agregar un nodo adicional al cluster de Kubernetes para reducir el tiempo promedio de repuesta en condiciones de "estrés".

### Acciones a seguir
El ASR de latencia ha sido cumplido satisfactoriamente y por ende se dejará la arquitectura como fue definida. 
