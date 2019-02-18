[Volver al sprint 1](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-1---Latencia)

## Estilo de arquitectura seleccionado

Se seleccionó el estilo de arquitectura LMAX debido a su utilidad para procesar un alto número de transacciones que no implican el procesamiento de un gran volumen de información.

## Tácticas de arquitectura utilizadas 

 1.	**Múltiples copias de procesamiento**

    De acuerdo con las decisiones de diseño que se han tomado hasta el momento, es necesario contar con un servicio que gestione integralmente las operaciones de control de acceso de usuarios autorizados en la plataforma (ASR HU-L1). Esto, nos permite proponer la implementación del procedimiento de autenticación Single Sign On (SSO).

    Debido a que las peticiones de autenticación se pueden hacer secuencialmente se implementará un balanceador de carga con la función de distribuir el procesamiento entre los webservices que instancian el SSO.

    Duplicar las instancias del Single Sign On para evitar cuellos de botella cuando las peticiones de autenticación se hagan secuencialmente.

2.	**Incrementar recursos**

    Entorno a procesador y memoria RAM

3.	**Minimizar el uso de recursos compartidos**

    En lo posible se hace uso de servicios externos. Para evitar que se sature el servidor principal, se va a implementar la autenticación mediante un servicio externo. 

## Modelos y vistas diseñadas durante este sprint

1.	Múltiples copias de procesamiento: [Modelo de red](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-1---Vistas-de-Arquitectura#modelo-de-red)
2.	Incrementar recursos: 
    a.	vista despliegue: Modelo de aplicación y modelo de red. 
    b.	Vista de concurrencia: modelo de asignación de concurrencia
3.	Minimizar el uso de recursos compartidos: Diagrama de despliegue o funcional.

Modelos y vistas diseñadas durante este sprint (Despliegue, Modelo app y modelo de red, modelo de concurrencia, modelo de componentes)

## Pruebas de latencia

Se realizaron las pruebas de desempeño/latencia utilizando los siguientes elementos:
* **Servidor SSO** configurado a través del servicio **Keycloak**.
    * http://190.27.246.243:8080/auth/
    * https://www.keycloak.org/
* **Programa java** encargado de realizar el llamado al servicio de autenticación.

### Login capa de seguridad, primera etapa .JAR.
[[/images/sprint1/PruebaBlazemeter1.png|PruebaBlazemeter1]]

### Login SSO Keycloak.
[[/images/sprint1/PruebaBlazemeter2.png|PruebaBlazemeter2]]

### Confirmación de Login exitoso.
[[/images/sprint1/PruebaBlazemeter3.png|PruebaBlazemeter3]]

•	Herramienta [Blazemeter](https://www.blazemeter.com/).
    Se configuró y realizó la prueba de latencia por medio de [Blazemeter](https://www.blazemeter.com/) haciendo uso del archivo JMX generado al realizar la operación de Login al servicio de seguridad SSO. 

### Configuración prueba de latencia en Blazemeter.
[[/images/sprint1/PruebaBlazemeter4.png|PruebaBlazemeter4]]

### Tipo de prueba. JMeter.
[[/images/sprint1/PruebaBlazemeter5.png|PruebaBlazemeter5]]

### Resultados prueba de latencia.
[[/images/sprint1/PruebaBlazemeter6.png|PruebaBlazemeter6]]

Con el resultado de la prueba de latencia que se llevó a cabo durante 20 minutos con la constante de 50 usuarios realizando la acción de inicio de sesión con el intervalo de 1 segundo entre cada solicitud, se comprueba que el servicio cumple con las exigencias del requerimiento arquitecturalmente significativo.
El tiempo de respuesta promedio del servicio es de 93,39 ms mientras que el requerimiento describe que este valor debe ser menor a 6 segundos.
La decisión de arquitectura implica agregar un balanceador de carga a la entrada de la misma. Se realizó la prueba de latencia tomando esto en cuenta y agregando el balanceador de carga para confirmar que a pesar de la latencia introducida por la implementación de este, el requerimiento de desempeño se sigue cumpliendo.

### Resumen prueba de latencia durante 20 minutos.
[[/images/sprint1/PruebaBlazemeter7.png|PruebaBlazemeter7]]