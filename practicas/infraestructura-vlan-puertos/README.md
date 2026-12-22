# Diseño base con VLAN y asignación de puertos

Topología jerárquica con salida hacia ISP y servidor web, segmentada por VLAN y distribución de puertos.

![Topología de infraestructura con VLAN y puertos](img/topologia.png)

## Archivos en `configuraciones/`

- **Equipos por CLI:** `R-Central.txt`, `ISP.txt`, `SW0.txt`, `SW1.txt`, `SW2.txt`, `SW3.txt` y `Comandos_Seguridad.txt`.
- **Referencia de hosts y servidor:** `Configuracion_Hosts.txt` y `Servidor_Web.txt`.

## Uso de las plantillas

1. Sustituye cada marcador entre comillas (`"IP"`, `"IP_PUBLICA"`, `"MASCARA"`, `"VLAN_ID"`, `"CONTRASEÑA"`) por los valores de tu diseño **sin incluir las comillas**.
2. Revisa qué enlaces van en modo `access` y cuáles en modo `trunk`. Si tres o más switches forman un triángulo sin Spanning Tree (STP) activo, puede ocurrir una tormenta de *broadcast*.
