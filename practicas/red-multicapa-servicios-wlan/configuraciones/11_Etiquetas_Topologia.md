# Etiquetas para la topología

Pulsa `N` en Packet Tracer y coloca cada nota junto al equipo correspondiente. Sustituye los marcadores de dirección por los valores del [plan de red](0_Guia_General.md). Mantén las contraseñas fuera del diagrama.

## Datos de la práctica
```text
Red de OLAM
Alumno: Pedro Antonio Cauich Pat
Grupo: 6° "C"
Docente: Ing. Marvin Alejandro Arceo Alcocer
Dominio: www.olam.com
```

---

## Routers y enlaces seriales

### R-Borde
```text
R-Borde (WAN Core Router)
[Se0/0/0]: "IP"/30 (Hacia R1)
[Se0/0/1]: "IP"/30 (Hacia R2)
RIPv2: Network "IP"
```

### R1
```text
R1 (HSRP Active - Priority 150)
[Se0/0/0]: "IP"/30
[Gi0/0.18] Admin: "IP"/27  (VIP: "IP")
[Gi0/0.19] Farmacia: "IP"/26 (VIP: "IP")
[Gi0/0.20] Consultorios: "IP"/26 (VIP: "IP")
[Gi0/0.21] Servers: "IP"/26 (VIP: "IP")
DHCP Server (VLAN 19 y 20)
RIPv2: Net "IP", "IP"
```

### R2
```text
R2 (HSRP Standby - Priority 100)
[Se0/0/1]: "IP"/30
[Gi0/0.18] Admin: "IP"/27  (VIP: "IP")
[Gi0/0.19] Farmacia: "IP"/26 (VIP: "IP")
[Gi0/0.20] Consultorios: "IP"/26 (VIP: "IP")
[Gi0/0.21] Servers: "IP"/26 (VIP: "IP")
DHCP Server (Backup)
RIPv2: Net "IP", "IP"
```

---

## Switches y puertos

### S1
```text
S1 (Switch Capa 3 - Core)
SVI VLAN 18 IP: "IP"/27
STP: Root Bridge (Priority 0)
Troncales:
- Gi0/1 -> R1 (Trunk - Native VLAN 18)
- Gi0/2 -> R2 (Trunk - Native VLAN 18)
- Fa0/1 -> S2 (Trunk - Native VLAN 18)
- Fa0/7 -> S3 (Trunk - Native VLAN 18)
Acceso:
- Fa0/5: PC-Admin (VLAN 18)
- Fa0/6: WLC_OLAM - GigabitEthernet1 (Acceso - VLAN 18)
- Fa0/8: WLC_OLAM - GigabitEthernet2 (Acceso - VLAN 20)
- Fa0/20: Servidor de Servicios (VLAN 21)
Seguridad: DHCP Snooping & DAI (Confianza en Gi0/1, Gi0/2, Fa0/1, Fa0/7)
```

### S2
```text
S2 (Switch Capa 2 - Acceso Izquierda)
SVI VLAN 18 IP: "IP"/27
Troncales:
- Fa0/1 -> S1 (Trunk - Native VLAN 18)
- Fa0/4 -> S3 (Trunk - Native VLAN 18)
Acceso:
- Fa0/10: PC-Farmacia1 (VLAN 19)
- Fa0/11: PC-Farmacia2 (VLAN 19)
Seguridad: Port-Security (Sticky, Max 2, Violación: Restrict, Aging 600 min)
DHCP Snooping & DAI (Confianza en Fa0/1, Fa0/4)
```

### S3
```text
S3 (Switch Capa 2 - Acceso Derecha)
SVI VLAN 18 IP: "IP"/27
Troncales:
- Fa0/7 -> S1 (Trunk - Native VLAN 18)
- Fa0/4 -> S2 (Trunk - Native VLAN 18)
Acceso:
- Gi0/1: LAP-1 (AP) - GigabitEthernet0 (acceso, VLAN 18)
- Fa0/15: PC-Consultorios2 (VLAN 20)
- Fa0/16: PC-Consultorios1 (VLAN 20)
Seguridad: Port-Security Estático (MAC Estáticas, Max 2, Violación: Shutdown, Aging 500 min)
DHCP Snooping & DAI (Confianza en Fa0/7, Fa0/4)
```

---

## Servicios y red inalámbrica

### Servidor_Servicios
```text
Servidor_Servicios
IP Estática: "IP"/26 (Gateway: "IP", DNS: "IP")
Servicios Activos (VLAN 21):
- RADIUS: WLC_OLAM, puerto 1812
- HTTP/HTTPS: Portal Corporativo (www.olam.com)
- DNS: A Records (olam.com & www.olam.com -> "IP")
```

### WLC_OLAM
```text
WLC_OLAM (Wireless Controller)
Puerto físico: GigabitEthernet1 (Management, conectado a S1 Fa0/6) y GigabitEthernet2 (Datos, conectado a S1 Fa0/8)
Admin IP (VLAN 18): "IP"/27 (Gateway: "IP")
Interfaz de clientes (VLAN 20): "IP"/26
Internal DHCP Server Scope: "IP" - "IP"
SSID: OLAM_WIFI
WPA2-Enterprise (RADIUS -> "IP")
```

### LAP-1
```text
LAP-1 (Access Point)
Puerto físico: GigabitEthernet0 (conectado a S3 Gi0/1)
IP Estática (VLAN 18): "IP"/27
Default Gateway: "IP"
Controller IP: "IP"
SSID: OLAM_WIFI (Canal: Automático)
```

---

## Equipos de usuario

*   **PC-Admin:**
    ```text
    PC-Admin (VLAN 18)
    IP Estática: "IP"/27
    GW: "IP" | DNS: "IP"
    Acceso SSH a Switches Habilitado
    ```
*   **PC-Farmacia1 & PC-Farmacia2:**
    ```text
    PC-Farmacia1 / PC-Farmacia2 (VLAN 19)
    IP Dinámica por DHCP (R1/R2)
    Rango IP: "IP" - "IP"
    ```
*   **PC-Consultorios1:**
    ```text
    PC-Consultorios1 (VLAN 20)
    MAC: 0001.4359.A87A
    IP Dinámica por DHCP (R1/R2)
    Rango IP: "IP" - "IP"
    ```
*   **PC-Consultorios2:**
    ```text
    PC-Consultorios2 (VLAN 20)
    MAC: 000C.8519.4724 (Port-Security Estático)
    IP Dinámica por DHCP (R1/R2)
    ```
*   **Laptop1 & Laptop2:**
    ```text
    Laptops Clientes (VLAN 20)
    SSID: OLAM_WIFI (WPA2-Enterprise)
    IP Dinámica por DHCP del WLC ("IP" - "IP")
    ```
