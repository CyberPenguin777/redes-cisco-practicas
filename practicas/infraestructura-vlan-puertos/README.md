# Diseño base con VLAN y asignación de puertos

Referencia visual de la topología base con segmentación por VLAN y distribución de puertos.

![Topología de infraestructura con VLAN y puertos](img/topologia.png)

## Notas de configuración

- Define tus VLAN, rangos de puertos y esquema de direccionamiento antes de cargar comandos.
- Revisa qué enlaces van en modo `access` y cuáles en modo `trunk`. Cuando tres o más switches forman un triángulo, confirma que Spanning Tree (STP) esté activo para evitar tormentas de *broadcast*.
