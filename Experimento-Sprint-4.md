**[Volver al sprint 4](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-4---Seguridad)**

# Experimento de Seguridad

<p align="justify">Antes de describir el desarrollo del experimento, es importante recordar que las tácticas utilizadas para esta parte del proyecto fueron:</p>

> Configuración de reglas y herramientas utilizando el estilo PACE para reducir el número de vulnerabilidades referenciadas en el <strong><a href="https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project" target="_blank">OWASP Top 10</a></strong>.

> Uso de componentes y técnicas de seguridad orientadas a mitigar las amenazas descritas en el patrón de ataques STRIDE.

## Diseño del experimento
<p align=justify>
Para la experimentación del sprint 4 se estructuraron una serie de practicas que generaran un marco integral de técnicas y componentes orientados a maximizar la seguridad del sistema. Entre los componentes más importantes se destacan: 
</p>

1. La aplicación desarrollada para crear los parqueaderos incorporando un algoritmo de encriptación en datos persistidos específicos y la utilización de técnicas para evitar ameanzas de seguridad de tipo Cross-site request forgery.
2. El Single Sign On (<strong><a href="https://www.keycloak.org/" target="_blank">Keycloak</a></strong>) implementado anteriormente para garantizar los controles de acceso respectivos. Adicionalmente, se implementan elementos para la mitigación de ataques de fuerza bruta y Cross-Origin.
3. La Evaluación y Análisis del código fuente de la aplicación con la herramienta <strong><a href="https://www.sonarqube.org/" target="_blank">SonarQube</a></strong> con el objeto de encontrar posibles bugs y vulnerabilidades.
4. Implementación de los servicios de seguridad de <strong><a href="https://www.cloudflare.com" target="_blank">Cloudflare</a></strong>. (Cifrado Universal SSL/TLS, CDN Global, Mitigación de ataques DDoS, Bloqueo de agente/usuario, etc.).

<p align=justify>
Tomando como referencia las tácticas anteriormente listadas y con el propósito de garantizar el atributo de Seguridad, se concibió un contexto holístico que permitiera analizar los diversos puntos en que se pueden integrar componentes, servicios y técnicas que ayuden a maximizar el grado de seguridad de la aplicación. Debido a que la seguridad es un atributo de calidad del software transversal a todos sus componenentes nuestros puntos de sensibilidad se localizaron en diversas instancias de la arquitectura.
Ya que la aplicación tiene definidas y distribuidas sus responsabilidades, requerimos que las interacciones entre los diferentes elementos, sobre todo entre entes externos a nuestra aplicación como son los usuarios, geolocalización, pasarela de pagos entre otros, sean trasmitidos se forma segura, es decir, no haya un atacante en la mitad (man in the middle) que sea capaz de extraer la información y luego suplantar a los usuarios reales del sistema.
Teniendo lo anterior en mente, se implementaron protocolos seguros como https y DNSSec para aumentar la complejidad de descifrar datos a la hora de un ataque.
Finalmente para analizar que lo implementado realmente cumpliera con su objetivo, se utilizó una herramiente de escaneo de vulnerabilidades en busca de lo que pudiera quedar expuesto.
</p>

### Título del experimento
> Seguridad del sistema utilizando diversos componentes, servicios y técnicas para la mitigación de vulnerabilidades desde un punto de vista Holístico.

### Propósito

<p align=justify>
El objetivo de este experimento fue satisfacer el <a href="https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/ASR" target="_blank"><strong>ASR S4</strong></a> implementando servicios, técnicas y principios que minimicen la probabilidad de incidencia de las principales amenazas de seguridad descritas en el patrón de ataques <strong>STRIDE</strong> y <strong>OWASP Top 10</strong>.
</p>

Validar el estilo y las tacticas en este punto de sensibilidad requirió:

1. **SSO en modo Cluster***
2. **CockroachDB en modo Cluster***
3. **[Aplicación de Pruebas](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/tree/master/Seguridad)***
4. **Servidor de Sonarqube**
5. **Implementación del servicio Clouflare**
5. **Escaneo de vulnerabilidades con Nessus**
>'*' En la sección Recursos Requeridos se describen detalladamente estos elementos

### Resultados esperados
<p align=justify>
Se esperaba que el sistema pudiese garantizar que, en primera instancia, cualquier petición al sistema se resolviera utilizando protocolos seguros garantizando en gran medida las comunicaciones seguras entre cada elemento del sistema. Adicionalmente, se buscaba que el sistema implementara medidas para mitigar vulnerabilidades del patrón de ataques STRIDE y que la base de código implementada no tuviera bugs ni vulnerabilidades tras generar un análisis para tal fin.			
</p>

### Recursos requeridos
<p align=justify>
Durante el desarrollo del experimento se configuraron los siguientes elementos:
</p>

* Cluster **[Kubernetes](https://kubernetes.io/)** creado en un entorno virtual sobre un Servidor Windows 2012 R2.
* Dominio de Internet - **[Nidoo](https://nidoo.arquitectosg4uniandes.com/auth/admin/)**.
* Configuración del servicio de seguridad en **[Clouflare](https://www.cloudflare.com)** y posterior ejecución del plan de pruebas utilizando Nessus.
* Servidor **[Sonarqube](https://www.sonarqube.org/)** para el análisis del código fuente de la aplicación.

<p align=justify>
La aplicación que se desarrolló para este experimento se implementó en Java  (utilizando el framework <a href="https://spring.io/" target="_blank"><strong>Spring</strong></a>). El objetivo de este desarrollo era conectarse al SSO (keycloak), generar un token de acceso y presentar dos páginas orientadas a:
</p>

* Presentar un formulario básico para la creación de un parqueadero.
* Listar los parqueaderos creados describiendo sus propiedades relevantes.

Las vistas de la aplicación lucen de esta manera:

[[/images/sprint3/Exp-S3-2.4.jpeg||alt=HappyApps]]

[[/images/sprint3/Exp-S3-2.5.jpeg||alt=HappyApps]]

### Esfuerzo estimado
<p align=justify>
En el esfuerzo estimado para lograr el experimento fue de aproximadamente 72 horas por parte de todos los miembros del grupo. Este tiempo estuvo orientado a:</p>

* Diseñar e implementar las características de seguridad en la Aplicación
* Configuraciones de Dominio y DNS's.
* Implementar el servicio de seguridad
* Ejecutar la integración de los componentes
* Realizar pruebas
* Documentar los resultados

### Resultados

#### Keycloak
<p align=justify>
En primer Lugar es importante resaltar las capacidades adicionales que brinda el SSO seleccionado en materia de sus defensas de seguridad. Keycloak garantiza una política de acceso basado en Headers donde permite establecer configuraciones relacionadas con:
</p>

1. **X-Frame-Options**
2. **Content-Security-Policy**
3. **X-Content-Type-Options**
4. **X-Robots-Tag**
5. **X-XSS-Protection**
6. **HTTP Strict Transport Security (HSTS)**

<p align=justify>
Las configuraciones anteriormente listadas generan mecanismos que ayudan, entre otras cosas, a garantizar el uso de HTTPS estricto en las comunicaciones, evitar que las páginas del SSO se indexen en motores de búsquedas, configurar un filtro Cross-Site Scripting (XSS) en el navegador del usuario previniendo al navegador de cargar la página cuando un ataque XSS es detectado y prevenir que las páginas sea incluidas en iframes que no sean de un origen autorizado. A continuación se presentan dos imágenes que permiten observar la parte de configuración dentro del SSO  y los detalles capturados en la consola del navegador como fruto de la activación de dichos mecanismos de seguridad.
</p>

[[/images/sprint4/Exp-S4-4.1.png||alt=HappyApps]]

Errores reportados al tratar de cargar el sitio sin acceder mediante el protocolo HTTPS:

[[/images/sprint4/Exp-S4-4.2.png||alt=HappyApps]]

El mensaje de error en la anterior imagen establece que las peticiones deber ser servidas a través de HTTPS.

[[/images/sprint4/Exp-S4-4.3.png||alt=HappyApps]]

<p align=justify>
En este error se asume que el dominio http://nidoo.arquitectosg4uniandes.com no pertenece a los orígenes seguros que se han configurado (definido así para probar la falla) y por tanto detiene la carga del aplicativo.
</p>

<p align=justify>
Estos mecanismos de seguridad no son los únicos que posee Keycloak, realmente es extensa la capacidad de configuración para mitigar amenazas de seguridad. La presente imagen ilustra otro segmento de seguridad orientado a mitigar los ataques de fuerza bruta por parte del SSO:
</p>

[[/images/sprint4/Exp-S4-4.4.png||alt=HappyApps]]

<p align=justify>
En la anterior imagen podemos observar como se puede configurar el SSO para bloquear un usuario después de realizar una cantidad de intentos predefinidos de acceso sin éxito, especificar cuanto tiempo se puede esperar entre intentos sin éxito, etc. Finalmente, pudimos evidenciar que el SSO también administra eficazmente el registro de eventos:
</p>

[[/images/sprint4/Exp-S4-4.5.png||alt=HappyApps]]

<p align=justify>
Como se comentó al principio de este experimento, los puntos de sensibilidad para el atributo de calidad de seguridad pueden ser varios dentro del marco de la arquitectura diseñada. Pudimos constatar que Keycloak ofrece una buena infraestructura de seguridad para evitar accesos no autorizados, pero este no constituye el único elemento de seguridad. A continuación presentamos los resultados obtenidos en el tópico del análisis del código fuente.
</p>

#### SonarQube

<p align=justify>
En el apartado relacionado con el análisis de la aplicación pudimos constatar la importancia de generar políticas y mecanismos para controlar la existencia de vulnerabilidades dentro del código. En el ejercicio del experimento tomamos la aplicación original y la pasamos por el analizador de SonarQube obteniendo las siguientes métricas:
</p>

[[/images/sprint4/Exp-S4-4.6.jpeg||alt=HappyApps]]

El código fuente que se analizó se resume en:

[[/images/sprint4/Exp-S4-4.7.jpeg||alt=HappyApps]]

y la configuración utilizada para hacer el análisis del código Java fue:

[[/images/sprint4/Exp-S4-4.8.jpeg||alt=HappyApps]]

<p align=justify>
Sin embargo, cuando se realizó una actualización al analizador de Java pudimos evidenciar la aparición de una vulnerabilidad en el código. Esta vulnerabilidad que no estaba registrada por el servidor de Sonarqube fue descubierta en primera instancia por un plugin opensource para el análisis de código instalado en el IDE llamado <a href="https://www.sonarlint.org/" target="_blank"><strong>SonarLint</strong></a>.</p>

<p align=justify>
 Este hallazgo nos lleva a considerar importante el hecho de que los aspectos de seguridad arrancan desde el mismo instante de la codificación del aplicativo y que las actualizaciones constantes de las herramientas de seguridad son un deber. La siguiente imagen describe la vulnerabilidad encontrada:
</p>

[[/images/sprint4/Exp-S4-4.9.png||alt=HappyApps]]

<p align=justify>
Finalmente se subsanó los hallazgos encontrados en el código y se revalidó el estado "A" de la aplicación en materia de Seguridad por parte de SonarQube.
</p>

#### Aplicación

<p align=justify>
La aplicación desarrollada para el experimento hace uso de principios y componentes que buscan minimizar la aparición de vulnerabilidades en materia de seguridad. Para este punto de sensibilidad se dirigió los esfuerzos de programación en dar al aplicativo la capacidad de persistir los datos encriptados. Más allá de los mecanismos de validación de datos que implementa la aplicación y los mecanismos propios de control de acceso y defensa ante amenazas de tipo Cross Site Request Forgery, se deseaba implementar una capa de seguridad que permitiera garantizar que los datos más sensible no permanecieran "transparentes" en la base de datos.
</p>

<p align=justify>
La siguiente imagen presenta un registro almacenado utilizando un sistema de encriptación proporcionado por el framework utilizado:
</p>

[[/images/sprint4/Exp-S4-4.10.png||alt=HappyApps]]

Técnicamente se implementa unos convertidores en las entidades que persisten los datos para lograr la encriptación, la cual es agnostica del motor de la base de datos que se utilice. Especificamente se utilizó **BouncyCastleAesCbcBytesEncryptor**, el cual implementa **[AES256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)** en modo **[Cipher Block Chaining (CBC)](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Cipher_Block_Chaining_%28CBC%29)** para la representación del campo en String. Los convertidores de los campos selectivamente encriptan y desencriptan la información de acuerdo a la lógica implementada (Presentación/Persistencia).

#### Configuración Dominio y HTTPS

<p align=justify>
Se activó el dominio arquitectosg4uniandes.com para poder iniciar la configuración de Cloudflare
</p>
[[/images/sprint4/Exp-S4-C1.jpg||alt=HappyApps]]

<p align=justify>
Al habilitar los DNS para que Cloudflare estuviera encargado de la administración del dominio, estuvieron disponibles las funcionalidades de seguridad y de monitoreo que ofrece el servicio. En nuestro caso vamos a utilizar Analytics, DNS, Crypto y Firewall.
</p>
[[/images/sprint4/Exp-S4-C2.jpg||alt=HappyApps]]

<p align=justify>
Se configuró el dominio para que tuviera hiciera uso del SSL y así poder ingresar a la aplicación con https.
</p>
[[/images/sprint4/Exp-S4-C3.jpg||alt=HappyApps]]

#### Configuración DNSSec

<p align=justify>
Se configuró también el DNSSec para que desde la misma resolución de nombres, no fuera posible para un atacante intercerptar y desviar el tráfico para sus servidores
</p>
[[/images/sprint4/Exp-S4-C5.jpg||alt=HappyApps]]

<p align=justify>
Como medida adicional, habilitamos el redireccionamiento de todo el tráfico hacia https. Esto para que ninguna página cargue sin seguridad.
</p>
[[/images/sprint4/Exp-S4-C6.jpg||alt=HappyApps]]

<p align=justify>
En la parte de monitoreo, ya se empezaron a obtener estadísticas de uso, con las amenazas más comunes en las invocaciones.
</p>
[[/images/sprint4/Exp-S4-C7.jpg||alt=HappyApps]]


#### Escaneo de Vulnerabilidades con Nessus

<p align=justify>
Para verificar la correcta configuración de la infraestructura se quizo hacer un paralelo entre qué vulnerabilidades tendría la solución sin aplicar las recomendaciones de seguridad versus tomando medidas para la infraestructura y aplicación desde un inicio estuvieran cubiertas con estrategias de seguridad.
La aplicación utilizada para el análisis de vulnerabilidades fue Nessus.
</p>
[[/images/sprint4/Exp-S4-C8.jpg||alt=HappyApps]]

<p align=justify>
Se realizaron 2 tipos de verificaciones, Escaneo Avanzado apuntando al nombre DNS (Advanced Scan - Aplicación por Host) y Escaneo Avanzado directo a la IP del servidor (Advanced Scan - Aplicación por IP Directo al server)
</p>
[[/images/sprint4/Exp-S4-C9.jpg||alt=HappyApps]]

<p align=justify>
En la opción por nombre DNS vemos que las vulnerabilidades encontradas fueron todas informativas, es decir, recomendaciones de mejores prácticas, pero en dado que no se implementen no habría riesgos en la seguridad.
</p>
[[/images/sprint4/Exp-S4-C10.jpg||alt=HappyApps]]

<p align=justify>
Este es el listado de las principales categorías de informativas encontradas.
</p>
[[/images/sprint4/Exp-S4-C11.jpg||alt=HappyApps]]

<p align=justify>
Cuando se realizó el escaneo directo al servidor se encontraron ya issues de seguridad Medios, Mixtos y Bajos. En contraste con la verificación por nombre DNS, se empieza a notar que el enmascaramiento de nuestra aplicación con una solución que nos brinda encripción, token de seguridad, y el hecho que el servidor que hostea nuestra aplicación no se expone de forma pública, ya nos empieza a mostrar mejoras en la seguridad.
</p>
[[/images/sprint4/Exp-S4-C12.jpg||alt=HappyApps]]

<p align=justify>
Aquí algunas categorías de issues Medios, Mixtos y Bajos encontrados.
</p>
[[/images/sprint4/Exp-S4-C13.jpg||alt=HappyApps]]

<p align=justify>
Dentro de los informativos encontramos, en este ejemplo, que la versión der servidor se puede estar mostrando. Esto en sí no es un issue de seguridad, pero se está exponiendo información que puede llevar a que un atacante empiece a escanear posibles vulnerabilidades que tiene, en este caso, el servidor web con una versión definida.
</p>
[[/images/sprint4/Exp-S4-C14.jpg||alt=HappyApps]]

<p align=justify>
Nosotros utilizamos el RDP para conectarnos al servidor, pero esta conexión no tiene un nivel de autenticación. Aquí un atacante puede desviar el tráfico y hacernos acceder a un sistema "copia" ficticio donde puede obtener nuestras contraseñas.
</p>
[[/images/sprint4/Exp-S4-C15.jpg||alt=HappyApps]]

<p align=justify>
Este issue va de la mano con el anterior, al no utilizar SSL como una capa encriptada de comunicación, un atacante facilmente puede capturar nuestro tráfico y desviarlo hacia un sistema ficticio, pensando que es el nuestro.
</p>
[[/images/sprint4/Exp-S4-C17.jpg||alt=HappyApps]]

<p align=justify>
También se tienen otras medidas como la habilitación de logs para ver desde dónde se están haciendo los llamados a la aplicación. Por ejemplo, ya que Nidoo unicamente va a funcionar en ciertos paises, podríamos por Firewall aceptar comunicaciones solamente de ciertas IP's que pertenezcan a dichas regiones.
</p>
[[/images/sprint4/Exp-S4-C16.jpg||alt=HappyApps]]


### Conclusiones

<p align=justify>
- La seguridad es un atributo integral y transversal en todo sistema de cómputo. Las aplicaciones Web no son ajenas a ello y por ende se deben tomar consideraciones en cada ámbito de la arquitectura que se diseña: Desde las persistencia de datos, el transporte de los mismos hasta su entrega o presentación hay que garantizar que las vulnerabilidades del sistema son mínimas.
</p>
<p align=justify>
- No hay un Sistema 100% seguro. El esfuerzo por garantizar la máxima seguridad debe incluir tópicos que abordan los ámbitos de hardware y software, y no solo eso, la intervención humana en todos lso niveles de interacción: Diseño, Desarrollo, Despliegue, Uso, etc.
</p>

<p align=justify>
- Es importante lograr un balance adecuado entre el atributo de calidad de la seguridad y los demás atributos que gobiernan nuestra arquitectura. Un cambio para favorecer la seguridad del sistema puede tener graves consecuencias en otros ambitos como el rendimiento y la capacidad de respuesta del sistema.
</p>

### Acciones a seguir
<p align=justify>
El ASR de disponibilidad ha sido cumplido satisfactoriamente y por ende se dejará la arquitectura como fue definida. No obstante, es importante resaltar que el trabajo en materia de seguridad es continuo y por ende, se debe mantener actualizando nuestros procedimientos y técnicas de seguridad en contra de las  las vulnerabilidades y los patrones de ataques que surgen y se actualizan cada día.
</p>