# Guía General del Proyecto Final: Simulación de Redes de Datos
**Asignatura:** Conmutación y enrutamiento de redes de datos
**Alumno:** Cauich Pat Pedro Antonio
**Docente:** Ing. Marvin Alejandro Arceo Alcocer
**Dominio Corporativo:** `www.olam.com`

---

## 🌐 1. Topología y Distribución Física
La topología está diseñada bajo un esquema de alta disponibilidad, redundancia y enrutamiento inter-VLAN. Consiste en:
1. **Redundancia a Nivel de Gateway (HSRP):** Los routers **R1** (Activo) y **R2** (Standby) proporcionan redundancia transparente para los clientes finales en todas las VLANs mediante una IP Virtual (VIP).
2. **Triángulo Redundante de Switches (STP):** Los switches `SW-CENTRAL`, `SW-LAN1` y `SW-LAN2` están interconectados con enlaces troncales redundantes. `SW-CENTRAL` está configurado como el Root Bridge de Spanning Tree (STP).
3. **Enrutamiento hacia el Borde:** El router **R-Borde** conecta a los routers **R1** y **R2** a través de enlaces seriales corriendo el protocolo de enrutamiento dinámico RIPv2.
4. **Servidores y Red Inalámbrica:** Incluye un **Servidor de Servicios Único** (que aloja HTTP/HTTPS, DNS y AAA RADIUS en `www.olam.com`) y una controladora inalámbrica (**WLC_OLAM**) que administra un Access Point (LAP-1).

### 🔌 Mapeo de Puertos y Enlaces de la Topología

| Dispositivo Origen | Interfaz Origen | Dispositivo Destino | Tipo de Enlace | VLAN Nativa / Acceso |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | `Gi0/1` | **R1** | Trunk (Enlace Router 1) | Native 18 (Allowed: 18,19,20,21) |
| **S1** | `Gi0/2` | **R2** | Trunk (Enlace Router 2) | Native 18 (Allowed: 18,19,20,21) |
| **S1** | `Fa0/1` | **S2** | Trunk (Enlace Principal) | Native 18 (Allowed: 18,19,20,21) |
| **S1** | `Fa0/5` | **PC Admin** | Acceso (VLAN 18) | VLAN 18 (Admin) |
| **S1** | `Fa0/6` | **WLC_OLAM** (`GigabitEthernet1`) | Acceso (Management) | VLAN 18 (Admin) |
| **S1** | `Fa0/7` | **S3** | Trunk (Enlace Principal) | Native 18 (Allowed: 18,19,20,21) |
| **S1** | `Fa0/8` | **WLC_OLAM** (`GigabitEthernet2`) | Acceso (Datos) | VLAN 20 (Consultorios) |
| **S1** | `Fa0/20` | **Servidor de Servicios** | Acceso (VLAN 21) | VLAN 21 (Server) |
| **S2** | `Fa0/1` | **S1** | Trunk (Enlace Principal) | Native 18 (Allowed: 18,19,20,21) |
| **S2** | `Fa0/4` | **S3** | Trunk (Enlace de Respaldo) | Native 18 (Allowed: 18,19,20,21) |
| **S2** | `Fa0/10` | **PC Farmacia 1** | Acceso (VLAN 19) | VLAN 19 (Farmacia) |
| **S2** | `Fa0/11` | **PC Farmacia 2** | Acceso (VLAN 19) | VLAN 19 (Farmacia) |
| **S3** | `Gi0/1` | **LAP-1 (AP)** (`Gi0`) | Trunk (Enlace AP) | Native 18 (Allowed: 18,20) |
| **S3** | `Fa0/4` | **S2** | Trunk (Enlace de Respaldo) | Native 18 (Allowed: 18,19,20,21) |
| **S3** | `Fa0/7` | **S1** | Trunk (Enlace Principal) | Native 18 (Allowed: 18,19,20,21) |
| **S3** | `Fa0/15` | **PC Consultorios 2** | Acceso (VLAN 20) | VLAN 20 (Consultorios) |
| **S3** | `Fa0/16` | **PC Consultorios 1** | Acceso (VLAN 20) | VLAN 20 (Consultorios) |

---

## 🛠️ 2. Esquema de Direccionamiento IP (Subneteo /24 Base 172.16.18.0)

| VLAN | Nombre / Función | Red Base | Máscara Decimal | Rango Útil | IP Virtual Gateway (HSRP) | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 20** | Consultorios | `172.16.18.0/26` | `255.255.255.192` | `172.16.18.1 - 172.16.18.62` | `172.16.18.1` | `172.16.18.63` |
| **VLAN 19** | Farmacia | `172.16.18.64/26` | `255.255.255.192` | `172.16.18.65 - 172.16.18.126` | `172.16.18.65` | `172.16.18.127` |
| **VLAN 21** | Server | `172.16.18.128/26` | `255.255.255.192` | `172.16.18.129 - 172.16.18.190` | `172.16.18.129` | `172.16.18.191` |
| **VLAN 18** | Admin / Gestión | `172.16.18.192/27` | `255.255.255.224` | `172.16.18.193 - 172.16.18.222` | `172.16.18.193` | `172.16.18.223` |
| **VLAN 990**| Pedro_Cauich | `172.16.99.0/24` | `255.255.255.0` | Puertos Apagados (Seguridad) | N/D | N/D |

---

## 🏷️ 3. Asignación de IPs por Dispositivo

| Dispositivo | Interfaz | Dirección IP | Máscara de Subred | Gateway Predeterminado |
| :--- | :--- | :--- | :--- | :--- |
| **R-Borde** | `Se0/0/0` (a R1) | `10.10.1.2` | `255.255.255.252` | N/D |
| | `Se0/0/1` (a R2) | `10.10.1.5` | `255.255.255.252` | N/D |
| **R1 (Activo)** | `Gi0/0.18` (Admin) | `172.16.18.194` (Física) | `255.255.255.224` | IP Virtual: `172.16.18.193` |
| | `Gi0/0.19` (Farmacia) | `172.16.18.66` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.65` |
| | `Gi0/0.20` (Consultorios)| `172.16.18.2` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.1` |
| | `Gi0/0.21` (Server) | `172.16.18.130` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.129` |
| | `Se0/0/0` (a R-Borde) | `10.10.1.1` | `255.255.255.252` | N/D |
| **R2 (Standby)**| `Gi0/0.18` (Admin) | `172.16.18.195` (Física) | `255.255.255.224` | IP Virtual: `172.16.18.193` |
| | `Gi0/0.19` (Farmacia) | `172.16.18.67` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.65` |
| | `Gi0/0.20` (Consultorios)| `172.16.18.3` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.1` |
| | `Gi0/0.21` (Server) | `172.16.18.131` (Física) | `255.255.255.192` | IP Virtual: `172.16.18.129` |
| | `Se0/0/1` (a R-Borde) | `10.10.1.6` | `255.255.255.252` | N/D |
| **S1** | VLAN 18 (SVI) | `172.16.18.196` | `255.255.255.224` | `172.16.18.193` (Virtual IP) |
| **S2** | VLAN 18 (SVI) | `172.16.18.197` | `255.255.255.224` | `172.16.18.193` (Virtual IP) |
| **S3** | VLAN 18 (SVI) | `172.16.18.198` | `255.255.255.224` | `172.16.18.193` (Virtual IP) |
| **PC-Admin** | Estático | `172.16.18.202` | `255.255.255.224` | `172.16.18.193` |
| **Servidor de Servicios** | Estático | `172.16.18.132` | `255.255.255.192` | `172.16.18.129` (Virtual IP) |
| **WLC_OLAM** | Management | `172.16.18.200` | `255.255.255.224` | `172.16.18.193` |
| | Virtual VLAN 20 | `172.16.18.4` | `255.255.255.192` | `172.16.18.1` |
| **LAP-1 (AP)** | Estático (de Admin) | `172.16.18.201` | `255.255.255.224` | `172.16.18.193` |
| **Hosts VLAN 19** | DHCP (R1/R2) | Dinámico | `255.255.255.192` | `172.16.18.65` (Virtual IP) |
| **Laptops VLAN 20**| DHCP (WLC_OLAM Internal) | Dinámico | `255.255.255.192` | `172.16.18.1` (Virtual IP) |

---

## ⚡ 4. Secuencia Crítica de Implementación
Para garantizar una simulación sin tormentas de broadcast ni problemas de redundancia, sigue este orden:
1. **Configuración Básica y SSH:** Aplícalo a todos los switches y routers.
2. **Creación de VLANs y SVI:** Configura las VLANs 18, 19, 20, 21 y 990 en los tres switches, asignando las direcciones SVI correspondientes.
3. **Enlaces Troncales en Switches:** Configura y fuerza los enlaces troncales, asegurando que la VLAN nativa sea la 18. *¡No olvides habilitar Gi0/2 en SW-CENTRAL para R2!*
4. **Habilitación de STP:** Configura `SW-CENTRAL` como Root Bridge (`priority 0`).
5. **Configuración del Router de Borde (R-Borde) y Enlaces Seriales:** Configura las IPs seriales y levanta las interfaces.
6. **Configuración de R1 y R2 (Router-on-a-Stick y HSRP):**
   * Configura las subinterfaces físicas.
   * Aplica los comandos HSRP (`standby 5 ip ...`, `standby 5 priority ...`, `standby 5 preempt`).
   * Configura los pools de DHCP en R1 y R2.
7. **Habilitar RIPv2:** Configura RIPv2 en R1, R2 y R-Borde para propagar las rutas WAN y LAN.
8. **Configuración de Seguridad en Switches:** DHCP Snooping, DAI, PortFast, BPDU Guard y apagado de puertos no utilizados.
9. **Configuración Gráfica de Servidores, WLC_OLAM, AP y Clientes Inalámbricos.**
