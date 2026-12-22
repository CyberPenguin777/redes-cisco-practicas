# Seguridad en capa 2 sobre switches

Plantillas para un escenario con router DHCP (`R1_DHCP`), tres switches (`SW-CENTRAL`, `SW-LAN1`, `SW-LAN2`), servidor de red (`SERVER`) e impresora en red (`Server_Impresion`).

![Topología de seguridad en capa 2](img/topologia.png)

## Archivos en `configuraciones/`

- **Router por CLI:** `R1_DHCP.txt` (subinterfaces 802.1Q y pools DHCP).
- **Switches por CLI:** `SW-CENTRAL_Seguridad.txt`, `SW-LAN1_Seguridad.txt` y `SW-LAN2_Seguridad.txt` (VLAN de puertos sin uso, *port security*, *DHCP snooping*, DAI, PortFast y BPDU Guard).
- **Servidores por interfaz gráfica:** `SERVER.md` (direccionamiento estático y servicios de `SERVER` y `Server_Impresion`).

## Uso de las plantillas

1. Sustituye cada valor entre comillas (`"IP_RED"`, `"IP_GATEWAY"`, `"MASCARA"`, `"VLAN_ID"`, `"VLAN_NATIVA"`, `"VLANS_DATOS"`, `"DIRECCION_MAC"`) por los datos de tu práctica **sin incluir las comillas**.
2. Configura primero las VLAN y enlaces troncales en los switches, después el router `R1_DHCP` y los servidores, y al final activa las políticas de seguridad (*port security*, *DHCP snooping* y DAI).
3. Comprueba el estado con `show port-security`, `show ip dhcp snooping binding`, `show ip arp inspection statistics` y `show interfaces status`.

> **Advertencia:** al cerrar puertos o definir modos `trunk` en topologías con triángulos de switches, verifica que STP opere correctamente para evitar tormentas de *broadcast*.
