# Conexión de los equipos de usuario

## Equipos de escritorio

| Equipo | Switch | Puerto | VLAN | Dirección MAC configurada en el puerto |
|---|---|---|---|---|
| PC-Farmacia1 | S2 | Fa0/10 | 19 | Aprendizaje automático (sticky) |
| PC-Farmacia2 | S2 | Fa0/11 | 19 | Aprendizaje automático (sticky) |
| PC-Consultorios1 | S3 | Fa0/16 | 20 | `0001.4359.A87A` |
| PC-Consultorios2 | S3 | Fa0/15 | 20 | `000C.8519.4724` |

En cada equipo de Consultorios, revisa **Config > FastEthernet0 > MAC Address** antes de conectar el cable. La dirección debe coincidir con la registrada en [S3](3_SW-LAN2.txt) para ese puerto.

Abre **Desktop > IP Configuration** y selecciona **DHCP**. Comprueba que la dirección pertenezca a la subred /26 de su VLAN y que la puerta de enlace sea la IP virtual de HSRP. El campo **DNS Server** debe indicar la dirección del servidor de servicios.

Si S3 desactiva un puerto por una infracción, corrige primero la dirección MAC. Desde el modo de configuración global de S3, reactiva el puerto afectado. Este ejemplo corresponde a PC-Consultorios2.

```ios
interface FastEthernet0/15
 shutdown
 no shutdown
```

## Equipos inalámbricos

Sigue las [instrucciones de conexión a OLAM_WIFI](8_AP_y_Clientes.md). Verifica que la controladora asigne una dirección de la VLAN 20.

## Prueba de conexión

En **Desktop > Command Prompt**, ejecuta `ping` con la IP virtual de la VLAN y luego con la del servidor. Si ambos responden, ejecuta `nslookup www.olam.com` y abre ese dominio en **Web Browser**. Si el servidor responde por IP y el nombre falla, revisa el DNS asignado al equipo.
