# Verificación de la red en Packet Tracer

Ejecuta los comandos de los equipos de red en modo privilegiado. Compara los resultados con el [plan de direccionamiento](0_Guia_General.md) de esta variante.

## Acceso administrativo (tareas 3 y 13)

```ios
show running-config | include hostname
show ip ssh
show running-config | include username
show running-config | begin banner motd
```

Revisa el nombre del equipo y el aviso de acceso. Comprueba que SSH use la versión 2 y que la cuenta de administración tenga privilegio 15.

En **Desktop > Command Prompt** de PC-Admin, ejecuta `ssh -l USUARIO IP`. Sustituye `USUARIO` por el nombre de la cuenta e `IP` por la dirección de administración de cada switch. Introduce la contraseña cuando la solicite el equipo. El indicador `#` señala que accediste al modo privilegiado.

## VLAN y árbol de expansión (tareas 4 a 6)

En cada switch, ejecuta `show vlan brief`. Las VLAN 18, 19, 20, 21 y 990 deben aparecer como `active`. Con `show ip interface brief`, revisa que `Vlan18` tenga la IP asignada al equipo y muestre `up` en ambas columnas de estado.

En S1, ejecuta `show spanning-tree vlan 18`. El mensaje `This bridge is the root` confirma que S1 es el puente raíz de esa VLAN.

## Puertos de acceso y enlaces troncales (tareas 7 y 8)

Ejecuta `show interfaces trunk`. Verifica que los enlaces troncales estén en estado `trunking`, con encapsulación 802.1Q y VLAN nativa 18. Comprueba que admitan las VLAN 18 a 21 entre switches. Usa `show vlan brief` para cotejar los puertos de acceso con la tabla de conexiones.

## Redundancia de la puerta de enlace (tarea 9)

Ejecuta `show standby brief` en R1 y R2. Con ambos routers disponibles, los grupos 18 a 21 deben aparecer como `Active` en R1 y `Standby` en R2.

Guarda una copia de la simulación. Desde un cliente, comprueba la respuesta de la IP virtual de su VLAN. Apaga R1 en la copia y espera a que R2 pase a `Active`. Repite la prueba con la misma IP. Al encender R1, comprueba que recupere el papel activo si tiene mayor prioridad y `preempt` habilitado.

## Asignación de direcciones (tareas 10 y 11)

En una PC de Farmacia y otra de Consultorios, abre **Desktop > IP Configuration**. Cambia de **Static** a **DHCP** y espera el mensaje `DHCP request successful`. Compara la IP y la MAC de cada equipo con las concesiones de `show ip dhcp binding` en R1 y R2.

## Seguridad de los puertos (tarea 14)

| Equipo | Comando | Resultado esperado |
|---|---|---|
| S2 | `show port-security interface FastEthernet0/10` | Aprendizaje sticky, máximo de dos direcciones, modo restrict y vencimiento de 600 minutos. |
| S3 | `show port-security interface FastEthernet0/15` | MAC estática, máximo de dos direcciones, modo shutdown y vencimiento de 500 minutos. |

Usa `show port-security address` para comprobar las [direcciones configuradas en S3](10_Hosts_Adicionales.md).

Revisa `show ip dhcp snooping` y `show ip arp inspection`. Compara las VLAN protegidas y los puertos de confianza con la configuración de cada switch. Si un cliente pierde conectividad, verifica su concesión DHCP y la asociación entre la IP y la MAC.

## Servicios y acceso inalámbrico (tareas 15 a 18)

1. Desde PC-Admin, ejecuta `nslookup www.olam.com`. El nombre debe resolverse a la IP del servidor. Abre el dominio en **Web Browser** y comprueba que aparezca el portal de OLAM.
2. Verifica que LAP-1 esté registrado en WLC_OLAM. Conecta cada laptop a `OLAM_WIFI` con su cuenta RADIUS.
3. Ejecuta `ipconfig` en ambas laptops. Deben recibir direcciones distintas del intervalo definido en la controladora para la VLAN 20. Prueba la conexión al servidor por IP y abre el portal por nombre.
