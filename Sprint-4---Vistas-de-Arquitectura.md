[Volver al sprint 4](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki/Sprint-4---Seguridad)

# ASR considerandos durante este sprint
* [ASR-S4 - Asegurar que los datos del cliente no sean filtrados hacia personas no autorizadas](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/19?milestone=206063)

## Estilo de arquitectura 

[[/images/sprint4/PaceGeneral.jpg|Pace General]]

El estilo de arquitectura que usaremos se basará en PACE utilizando los servicios de CLOUDFARE, tales como:
HTTPS basado en el protocolo SSL / TLS para cifrar la información al momento de transferirla.
DNSSEC, (DNS seguro) que usa un caller id para garantizar que el router dirija al servidor que desea el usuario, impidiendo que un hombre en la mitad cambié el destino.
Access, el cual garantiza que un usuario no pueda ingresar a un sitio especifico sin los permisos que este requiere, para ello maneja el sistema de credenciales. 
Rate Limiting, que limita la cantidad de peticiones y accesos hacia la aplicación para evitar ataques de DoS.
Firewall, que se encarga de detectar y bloquear amenazas que puedan explotar las vulnerabilidades de la red o de la aplicación, esto utilizando la configuración de reglas que provee OWASP Top 10.
Finalmente, la arquitectura queda de la siguiente manera:

[[/images/sprint4/PaceNidoo.jpg|Pace Nidoo]]

## Tácticas:

En nuestra arquitectura vamos a utilizar las siguientes tácticas:

- táctica o configuración de reglas, para evitar la explotación de vulnerabilidades, que nos brinda OWASP Top 10. Esto a través del servicio de firewall que nos brinda Cloudflare.
- táctica STRIDE basada en los servicios que brinda cloudfare, explicados anteriormente en el estilo de la arquitectura:

**Spoofing:** evitar esta amenaza utilizando el servicio DNSSEC.

**Tampering:** los usuarios tienen que ser autorizados, a través del servicio de Access lograr acceder a los servicios de la aplicación, de otra manera no podrán ingresar para alterar la información.

**Information disclosure:** toda la información y las peticiones enviadas hacia la aplicación utilizan HTTPS. Este último usa el protocolo TLS para cifrar la información y de esta manera no permitir que usuarios sin autorización puedan acceder a la información de Nidoo.

**DoS:** para evitar que se puedan hacer ataques de denegación de servicio se usa Rate Limiting.

## Diagrama de red

[[/images/sprint4/DiagramaRed.jpg|Diagrama Red]]

## Vista funcional (Diagrama de componentes)

[[/images/sprint4/DiagramaComponentes.jpg|Diagrama Componentes]]

## Vista de desarrollo (Modelo de Desarrollo)

<p style="text-align:justify"></p>

[[/images/sprint4/ModeloDesarrollo.png|Modelo de desarrollo]]

## Vista de contexto (Diagrama de contexto)

[[/images/sprint4/DiagramaContexto.png|Diagrama de Contexto]]