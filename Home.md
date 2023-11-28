El **caso de uso 17** está dedicado a la información relativa a la recepción y publicación en tiempo real de la posición de los trabajadores en la carretera cuando estos presenten un riesgo para sí mismos o para los conductores. Este servicio incluye la información generada por los **Chalecos Conectados**

Esta información podrá ser enviada a la plataforma DGT 3.0 o bien por dispositivos de IoT o bien por Apps que se puedan utilizar para posicionar estos elementos en la vía.
La plataforma cuenta con la funcionalidad para la **publicación (envío)** de información a través de una API REST.
La funcionalidad de publicación requiere de certificados de acceso distintos que deben ser solicitados y suministrados por DGT 3.0. Estos certificados, de no haber sido solicitados ya, se deberán solicitar a [_soporte@cmobility30.es_](mailto:soporte@cmobility30.es).

A continuación se muestra la URL con las que se accede a la funcionalidad:
| Modo | URL | Descripción |
|------|-----|-------------|
| Publicación | <https://pre.cmobility30.es/use-case-17> | Endpoint del entorno de integración de clientes para la publicación |

A continuación se describe la funcionalidad.

## Publicación

Este caso de uso dispone de una API REST para la publicación (envío) de los datos por parte de las empresas que así lo deseen. En los siguientes apartados se pueden encontrar los detalles de esta:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://gitlab.cs.cmobility30.es/dgt3.0_esp/general/-/wikis/home)

- Los detalles de las tablas maestras y datos que pueden componer el evento:

> [Tablas Maestras](/Tablas-Maestras)

- Información relativa al evento que se debe enviar:

> [Tablas Maestras](/Tablas-Maestras)
