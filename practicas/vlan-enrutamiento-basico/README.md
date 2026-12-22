# Conmutación básica, VLAN y enrutamiento inter-VLAN

Topología jerárquica con un router y tres switches. Los archivos de `configuraciones/` son plantillas base para cada equipo (`R-Central`, `SW-Central`, `SW-1`, `SW-2`).

![Topología de conmutación básica y enrutamiento inter-VLAN](img/topologia.png)

## Uso de las plantillas

1. Sustituye cada valor entre comillas (`"IP"`, `"MASCARA"`, `"VLAN_ID"`, `"VLAN_NATIVA"`, `"VLANS_PERMITIDAS"`) por los datos de tu diseño **sin incluir las comillas**.
2. Carga los comandos por equipo desde `enable` → `configure terminal`.
3. Verifica enlaces y tablas con `show vlan brief`, `show interfaces trunk` y `show ip route`.

> **Advertencia:** en enlaces entre switches, revisa los modos `trunk` y `access`. Si formas triángulos de switches sin STP activo, puede ocurrir una tormenta de *broadcast*.
