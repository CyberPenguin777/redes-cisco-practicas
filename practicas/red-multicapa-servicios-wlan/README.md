# Red multicapa con servicios y acceso inalámbrico

Diseño integrado con conmutación, enrutamiento, servidor de servicios y red inalámbrica (WLC y puntos de acceso). Incluye la variante `configuraciones-1-cable/` con enlace troncal único.

![Topología de red multicapa con servicios y WLAN](img/topologia.png)

## Uso de las plantillas

1. Sustituye cada valor entre comillas (`"IP"`, `"MASCARA"`, `"VLAN_ID"`, `"VLAN_NATIVA"`, `"VLANS_PERMITIDAS"`) por los datos de tu diseño **sin incluir las comillas**.
2. Configura primero los switches, después los routers y al final el servidor, el WLC y los clientes.
3. Verifica conectividad con `show vlan brief`, `show ip interface brief` y `show ip route`.

> **Advertencia:** comprueba los modos `trunk` y `access` antes de habilitar enlaces redundantes. Si se forman triángulos de switches sin STP activo, puede producirse una tormenta de *broadcast*.
