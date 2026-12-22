# Red multicapa con servicios y acceso inalámbrico

Diseño integrado con conmutación, enrutamiento, servidor de servicios y red inalámbrica (WLC y puntos de acceso). Incluye la variante `configuraciones-1-cable/` con enlace troncal único.

![Topología de red multicapa con servicios y WLAN](img/topologia.png)

## Archivos por tipo de configuración

Dentro de `configuraciones/` y `configuraciones-1-cable/` las plantillas se dividen según el método de captura:

- **Configuración por CLI (`.txt`):**
  - Switches: `1_SW-CENTRAL.txt`, `2_SW-LAN1.txt`, `3_SW-LAN2.txt`.
  - Routers: `4_R-Borde.txt`, `4_R1.txt`, `4_R2.txt`.
  - Estación de administración: `9_PC_Admin.txt`.
- **Configuración por interfaz gráfica / GUI (`.md`):**
  - Guía de orden y cableado: `0_Guia_General.md`, `11_Etiquetas_Topologia.md`, `12_Guia_Verificacion_Rubrica.md`.
  - Servidor de servicios (DHCP, DNS, AAA/RADIUS): `5_Servidor_Servicios.md`.
  - Controlador inalámbrico (WLC Web GUI): `7_WLC_Configuracion.md`.
  - Puntos de acceso y clientes inalámbricos: `8_AP_y_Clientes.md`.
  - Hosts adicionales: `10_Hosts_Adicionales.md`.

## Uso de las plantillas

1. Sustituye cada valor entre comillas (`"IP"`, `"MASCARA"`, `"VLAN_ID"`, `"CONTRASEÑA"`) por los datos de tu diseño **sin incluir las comillas**.
2. Configura primero los switches y routers por CLI, y después aplica las guías visuales para el servidor, el WLC, los puntos de acceso y los hosts.
3. Verifica conectividad con `show vlan brief`, `show ip interface brief` y `show ip route`.

> **Advertencia:** comprueba los modos `trunk` y `access` antes de habilitar enlaces redundantes. Si se forman triángulos de switches sin STP activo, puede producirse una tormenta de *broadcast*.
