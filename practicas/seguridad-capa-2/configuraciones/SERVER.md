> **Plantilla base (interfaz gráfica):** sustituye los valores entre comillas por los de tu diseño, sin incluir las comillas.

# Servidores en la topología de seguridad en capa 2

Esta guía cubre la configuración visual de `SERVER` y `Server_Impresion` en el simulador.

## `SERVER` (servidor de red)

1. Abre el equipo y ve a **Desktop → IP Configuration**.
2. Selecciona **Static** y asigna:
   - **IPv4 Address:** `"IP_SERVER"`
   - **Subnet Mask:** `"MASCARA"`
   - **Default Gateway:** `"IP_GATEWAY_VLAN_SERVIDORES"`
   - **DNS Server:** `"IP_SERVER"` (si este equipo resuelve nombres) o `"IP_DNS"`
3. En la pestaña **Services**, activa únicamente los servicios que pida tu práctica (por ejemplo DNS, HTTP o Syslog) y apaga los que no uses.
   - Si tu escenario utiliza `R1_DHCP` como servidor DHCP, mantén **DHCP** en **Off** en este servidor para evitar respuestas duplicadas y bloqueos de *DHCP snooping*.

## `Server_Impresion` (equipo o impresora en red)

1. Abre el equipo y ve a **Config → Interface → FastEthernet0** (o **Desktop → IP Configuration** si es un host).
2. Selecciona **Static** y asigna:
   - **IPv4 Address:** `"IP_IMPRESORA"`
   - **Subnet Mask:** `"MASCARA"`
   - **Default Gateway:** `"IP_GATEWAY_VLAN_SERVIDORES"`
   - **DNS Server:** `"IP_DNS"`
3. Verifica que el puerto del switch donde se conecta esté asignado a la VLAN de servidores o acceso correspondiente y no a la VLAN de puertos sin uso.

## Verificación rápida

- Ejecuta `ping "IP_SERVER"` desde un cliente autorizado.
- Comprueba en `SW-CENTRAL` con `show ip dhcp snooping binding` y `show ip arp inspection statistics` que el tráfico legítimo no se descarte.
