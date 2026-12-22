# Guía de Diseño: Etiquetas Faltantes para la Topología en Packet Tracer
**Propósito:** Cumplir al 100% con el criterio de *"Calidad del Diseño"* de la rúbrica (Organización, Orden, Estructura y Etiquetas o Nombres descriptivos). Coloca estas notas de texto (tecla `N` en Packet Tracer) cerca de cada dispositivo en tu área de trabajo.

---

## 🏷️ 1. Etiquetas Generales (En la parte superior de la topología)
Crea un cuadro de texto grande en una esquina visible:
```text
==================================================
PROYECTO INTEGRADOR DE REDES - EMPRESA OLAM
Alumno: Pedro Antonio Cauich Pat
Grupo: 6° "C"
Docente: Ing. Marvin Alejandro Arceo Alcocer
Dominio Corporativo: www.olam.com
==================================================
CREDENTIALS:
- SSH User: admin1 / Pass: cisco123
- Privileged Mode secret: cisco123
- RADIUS Key: cisco123
==================================================
```

---

## 🏷️ 2. Etiquetas en Routers y Enlaces Seriales (WAN)
Coloca estas etiquetas directamente al lado de cada router y sus interfaces seriales:

### **R-Borde**
```text
R-Borde (WAN Core Router)
[Se0/0/0]: 10.10.1.2/30 (Hacia R1)
[Se0/0/1]: 10.10.1.5/30 (Hacia R2)
RIPv2: Network 10.0.0.0
```

### **R1 (Active HSRP)**
```text
R1 (HSRP Active - Priority 150)
[Se0/0/0]: 10.10.1.1/30
[Gi0/0.18] SVI Admin: 172.16.18.194/27  (VIP: 172.16.18.193)
[Gi0/0.19] SVI Farmacia: 172.16.18.66/26 (VIP: 172.16.18.65)
[Gi0/0.20] SVI Consultorios: 172.16.18.2/26 (VIP: 172.16.18.1)
[Gi0/0.21] SVI Servers: 172.16.18.130/26 (VIP: 172.16.18.129)
DHCP Server (VLAN 19 y 20)
RIPv2: Net 10.0.0.0, 172.16.0.0
```

### **R2 (Standby HSRP)**
```text
R2 (HSRP Standby - Priority 100)
[Se0/0/1]: 10.10.1.6/30
[Gi0/0.18] SVI Admin: 172.16.18.195/27  (VIP: 172.16.18.193)
[Gi0/0.19] SVI Farmacia: 172.16.18.67/26 (VIP: 172.16.18.65)
[Gi0/0.20] SVI Consultorios: 172.16.18.3/26 (VIP: 172.16.18.1)
[Gi0/0.21] SVI Servers: 172.16.18.131/26 (VIP: 172.16.18.129)
DHCP Server (Backup)
RIPv2: Net 10.0.0.0, 172.16.0.0
```

---

## 🏷️ 3. Etiquetas en Switches (VLANs, SVI y STP)
Coloca estas etiquetas cerca de cada Switch para documentar la estructura de la red:

### **S1 (Switch L3 - Core/Distribución)**
```text
S1 (Switch Capa 3 - Core)
SVI VLAN 18 IP: 172.16.18.196/27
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

### **S2 (Switch L2 - Acceso Izquierda)**
```text
S2 (Switch Capa 2 - Acceso Izquierda)
SVI VLAN 18 IP: 172.16.18.197/27
Troncales:
- Fa0/1 -> S1 (Trunk - Native VLAN 18)
- Fa0/4 -> S3 (Trunk - Native VLAN 18)
Acceso:
- Fa0/10: PC-Farmacia1 (VLAN 19)
- Fa0/11: PC-Farmacia2 (VLAN 19)
Seguridad: Port-Security (Sticky, Max 2, Violación: Restrict, Aging 600 min)
DHCP Snooping & DAI (Confianza en Fa0/1, Fa0/4)
```

### **S3 (Switch L2 - Acceso Derecha)**
```text
S3 (Switch Capa 2 - Acceso Derecha)
SVI VLAN 18 IP: 172.16.18.198/27
Troncales:
- Fa0/7 -> S1 (Trunk - Native VLAN 18)
- Fa0/4 -> S2 (Trunk - Native VLAN 18)
Acceso:
- Gi0/1: LAP-1 (AP) - GigabitEthernet0 (Trunk - VLAN 18,20)
- Fa0/15: PC-Consultorios2 (VLAN 20)
- Fa0/16: PC-Consultorios1 (VLAN 20)
Seguridad: Port-Security Estático (MAC Estáticas, Max 2, Violación: Shutdown, Aging 500 min)
DHCP Snooping & DAI (Confianza en Fa0/7, Fa0/4)
```

---

## 🏷️ 4. Etiquetas en Servidor, WLC y LAP-1
Coloca estas etiquetas sobre cada elemento de servicios:

### **Servidor_Servicios (Único Servidor Multiusos)**
```text
Servidor_Servicios
IP Estática: 172.16.18.132/26 (Gateway: 172.16.18.129, DNS: 172.16.18.132)
Servicios Activos (VLAN 21):
- HTTP/HTTPS: Portal Corporativo (www.olam.com)
- DNS: A Records (olam.com & www.olam.com -> 172.16.18.132)
- AAA/RADIUS: Port 1812, Key 'cisco123', Client: WLC_OLAM (172.16.18.200)
```

### **WLC_OLAM (Wireless LAN Controller)**
```text
WLC_OLAM (Wireless Controller)
Puerto físico: GigabitEthernet1 (Management, conectado a S1 Fa0/6) y GigabitEthernet2 (Datos, conectado a S1 Fa0/8)
Admin IP (VLAN 18): 172.16.18.200/27 (Gateway: 172.16.18.193)
WLC Virtual IP (VLAN 20): 172.16.18.4/26
Internal DHCP Server Scope: 172.16.18.10 - 172.16.18.50
WLAN Profile: WiFi_Enterprise (SSID: Empresa_WiFi)
WPA2-Enterprise (RADIUS -> 172.16.18.132)
```

### **LAP-1 (Lightweight Access Point)**
```text
LAP-1 (Access Point)
Puerto físico: GigabitEthernet0 (conectado a S3 Gi0/1)
IP Estática (VLAN 18): 172.16.18.201/27
Default Gateway: 172.16.18.193
Controller IP: 172.16.18.200
SSID: Empresa_WiFi (Canal: Automático)
```

---

## 🏷️ 5. Etiquetas en Hosts Finales (PC y Laptops)
Coloca estas notas de texto debajo de las computadoras:

*   **PC-Admin:**
    ```text
    PC-Admin (VLAN 18)
    IP Estática: 172.16.18.202/27
    GW: 172.16.18.193 | DNS: 172.16.18.132
    Acceso SSH a Switches Habilitado
    ```
*   **PC-Farmacia1 & PC-Farmacia2:**
    ```text
    PC-Farmacia1 / PC-Farmacia2 (VLAN 19)
    IP Dinámica por DHCP (R1/R2)
    Rango IP: 172.16.18.75 - 172.16.18.126
    ```
*   **PC-Consultorios1:**
    ```text
    PC-Consultorios1 (VLAN 20)
    IP Dinámica por DHCP (R1/R2)
    Rango IP: 172.16.18.10 - 172.16.18.62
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
    SSID: Empresa_WiFi (WPA2-Enterprise)
    IP Dinámica por DHCP del WLC (172.16.18.10 - .50)
    Laptop1 User: user1 / Pass: user1Pass
    Laptop2 User: user2 / Pass: user2Pass
    ```
