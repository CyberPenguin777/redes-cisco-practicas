# Seguridad en capa 2 sobre switches

Plantillas enfocadas en endurecimiento de switches (`SW-CENTRAL`, `SW-LAN1`, `SW-LAN2`).

![Topología de seguridad en capa 2](img/topologia.png)

## Uso de las plantillas

1. Sustituye cada valor entre comillas (`"IP"`, `"MASCARA"`, `"VLAN_ID"`, `"VLAN_NATIVA"`, `"VLANS_PERMITIDAS"`) por los datos de tu práctica **sin incluir las comillas**.
2. Aplica primero la configuración base de VLAN y enlaces troncales, y luego las políticas de seguridad.
3. Comprueba el estado de puertos con `show port-security` y `show interfaces status`.

> **Advertencia:** al cerrar puertos o definir modos `trunk` en topologías con triángulos de switches, verifica que STP opere correctamente para evitar tormentas de *broadcast*.
