# Servidores de la red de capa 2

En Packet Tracer, asigna una dirección fija a cada servidor para que los clientes puedan localizarlo después de reiniciar la simulación. Sustituye los marcadores entre comillas por los datos de tu red y omite las comillas.

## `SERVER` (servidor de red)

1. Abre el equipo y ve a **Desktop → IP Configuration**.
2. Selecciona **Static** y completa los campos de red.
   - **IPv4 Address:** `"IP_SERVER"`
   - **Subnet Mask:** `"MASCARA"`
   - **Default Gateway:** `"IP_GATEWAY_VLAN_SERVIDORES"`
   - **DNS Server:** `"IP_SERVER"` (si este equipo resuelve nombres) o `"IP_DNS"`
3. En la pestaña **Services**, activa únicamente los servicios que pida tu práctica (por ejemplo DNS, HTTP o Syslog) y apaga los que no uses.
   - Si tu escenario utiliza `R1_DHCP` como servidor DHCP, mantén **DHCP** en **Off** en este servidor para evitar respuestas duplicadas y bloqueos de *DHCP snooping*.

## `Server_Impresion` (equipo o impresora en red)

1. Abre el equipo y ve a **Config → Interface → FastEthernet0** (o **Desktop → IP Configuration** si es un host).
2. Selecciona **Static** y completa los campos de red.
   - **IPv4 Address:** `"IP_IMPRESORA"`
   - **Subnet Mask:** `"MASCARA"`
   - **Default Gateway:** `"IP_GATEWAY_VLAN_SERVIDORES"`
   - **DNS Server:** `"IP_DNS"`
3. Verifica que el puerto del switch donde se conecta esté asignado a la VLAN de servidores o acceso correspondiente y no a la VLAN de puertos sin uso.

## Prueba de conectividad

- Ejecuta `ping "IP_SERVER"` desde un cliente autorizado.
- Comprueba en `SW-CENTRAL` con `show ip dhcp snooping binding` y `show ip arp inspection statistics` que el tráfico legítimo no se descarte.
