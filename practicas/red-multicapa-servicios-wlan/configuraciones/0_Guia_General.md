# Red multicapa con dos enlaces de acceso para la controladora

Conmutación y enrutamiento de redes de datos

Docente a cargo · Ing. Marvin Alejandro Arceo Alcocer

Los equipos usan la IP virtual de su VLAN como puerta de enlace. HSRP permite que R2 asuma esa función si R1 deja de responder. En los enlaces entre switches, STP evita los bucles y toma a S1 como puente raíz.

R1 y R2 intercambian rutas con R-Borde mediante RIPv2. El servidor aloja `www.olam.com` y autentica a los usuarios de la red inalámbrica mediante RADIUS.

## Conexiones físicas

| Origen | Interfaz | Destino | Enlace | VLAN nativa o de acceso |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | `Gi0/1` | **R1** | Troncal | Nativa 18 (permitidas de 18 a 21) |
| **S1** | `Gi0/2` | **R2** | Troncal | Nativa 18 (permitidas de 18 a 21) |
| **S1** | `Fa0/1` | **S2** | Troncal principal | Nativa 18 (permitidas de 18 a 21) |
| **S1** | `Fa0/5` | **PC Admin** | Acceso (VLAN 18) | VLAN 18 (Admin) |
| **S1** | `Fa0/6` | **WLC_OLAM** (`GigabitEthernet1`) | Acceso de administración | VLAN 18 (Admin) |
| **S1** | `Fa0/7` | **S3** | Troncal principal | Nativa 18 (permitidas de 18 a 21) |
| **S1** | `Fa0/8` | **WLC_OLAM** (`GigabitEthernet2`) | Acceso de datos | VLAN 20 (Consultorios) |
| **S1** | `Fa0/20` | **Servidor de Servicios** | Acceso (VLAN 21) | VLAN 21 (Server) |
| **S2** | `Fa0/1` | **S1** | Troncal principal | Nativa 18 (permitidas de 18 a 21) |
| **S2** | `Fa0/4` | **S3** | Troncal de respaldo | Nativa 18 (permitidas de 18 a 21) |
| **S2** | `Fa0/10` | **PC Farmacia 1** | Acceso (VLAN 19) | VLAN 19 (Farmacia) |
| **S2** | `Fa0/11` | **PC Farmacia 2** | Acceso (VLAN 19) | VLAN 19 (Farmacia) |
| **S3** | `Gi0/1` | **LAP-1 (AP)** (`Gi0`) | Acceso | VLAN 18 (Admin) |
| **S3** | `Fa0/4` | **S2** | Troncal de respaldo | Nativa 18 (permitidas de 18 a 21) |
| **S3** | `Fa0/7` | **S1** | Troncal principal | Nativa 18 (permitidas de 18 a 21) |
| **S3** | `Fa0/15` | **PC Consultorios 2** | Acceso (VLAN 20) | VLAN 20 (Consultorios) |
| **S3** | `Fa0/16` | **PC Consultorios 1** | Acceso (VLAN 20) | VLAN 20 (Consultorios) |

---

## Subredes y máscaras

| VLAN | Nombre / Función | Red Base | Máscara Decimal | Rango Útil | IP Virtual Gateway (HSRP) | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 20** | Consultorios | `"IP"/26` | `"MASCARA"` | `"IP" - "IP"` | `"IP"` | `"IP"` |
| **VLAN 19** | Farmacia | `"IP"/26` | `"MASCARA"` | `"IP" - "IP"` | `"IP"` | `"IP"` |
| **VLAN 21** | Server | `"IP"/26` | `"MASCARA"` | `"IP" - "IP"` | `"IP"` | `"IP"` |
| **VLAN 18** | Admin / Gestión | `"IP"/27` | `"MASCARA"` | `"IP" - "IP"` | `"IP"` | `"IP"` |
| **VLAN 990**| Pedro_Cauich | `"IP"/24` | `"MASCARA"` | Puertos desactivados | N/D | N/D |

---

## Direcciones por dispositivo

| Dispositivo | Interfaz | Dirección IP | Máscara de Subred | Gateway Predeterminado |
| :--- | :--- | :--- | :--- | :--- |
| **R-Borde** | `Se0/0/0` (a R1) | `"IP"` | `"MASCARA"` | N/D |
| | `Se0/0/1` (a R2) | `"IP"` | `"MASCARA"` | N/D |
| **R1 (Activo)** | `Gi0/0.18` (Admin) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.19` (Farmacia) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.20` (Consultorios)| `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.21` (Server) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Se0/0/0` (a R-Borde) | `"IP"` | `"MASCARA"` | N/D |
| **R2 (Standby)**| `Gi0/0.18` (Admin) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.19` (Farmacia) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.20` (Consultorios)| `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Gi0/0.21` (Server) | `"IP"` (Física) | `"MASCARA"` | IP Virtual: `"IP"` |
| | `Se0/0/1` (a R-Borde) | `"IP"` | `"MASCARA"` | N/D |
| **S1** | VLAN 18 (SVI) | `"IP"` | `"MASCARA"` | `"IP"` (IP virtual) |
| **S2** | VLAN 18 (SVI) | `"IP"` | `"MASCARA"` | `"IP"` (IP virtual) |
| **S3** | VLAN 18 (SVI) | `"IP"` | `"MASCARA"` | `"IP"` (IP virtual) |
| **PC-Admin** | Estático | `"IP"` | `"MASCARA"` | `"IP"` |
| **Servidor de Servicios** | Estático | `"IP"` | `"MASCARA"` | `"IP"` (IP virtual) |
| **WLC_OLAM** | Management | `"IP"` | `"MASCARA"` | `"IP"` |
| | Virtual VLAN 20 | `"IP"` | `"MASCARA"` | `"IP"` |
| **LAP-1 (AP)** | Estático (de Admin) | `"IP"` | `"MASCARA"` | `"IP"` |
| **Hosts VLAN 19** | DHCP (R1/R2) | Dinámico | `"MASCARA"` | `"IP"` (IP virtual) |
| **Laptops VLAN 20**| DHCP (WLC_OLAM) | Dinámico | `"MASCARA"` | `"IP"` (IP virtual) |

---


## Orden de configuración

1. Asigna un nombre a cada equipo y configura SSH. Crea las VLAN indicadas en la tabla y asigna una IP de administración a cada switch.
2. Configura los enlaces troncales con la VLAN nativa 18. Comprueba el enlace de S1 a R2 por `Gi0/2` y asigna a S1 la prioridad 0 en STP.
3. Activa los enlaces seriales hacia R-Borde. En R1 y R2 configura una subinterfaz por VLAN. Los grupos HSRP del 18 al 21 coinciden con sus respectivas VLAN.
4. Configura DHCP y anuncia las redes mediante RIPv2. Reserva rangos distintos para cada servidor DHCP que atienda la misma subred.
5. Aplica las medidas de seguridad de los switches y desactiva los puertos libres.
6. Configura el [servidor](5_Servidor_Servicios.md) y la [controladora](7_WLC_Configuracion.md). Conecta el [punto de acceso](8_AP_y_Clientes.md) y los [equipos de escritorio](10_Hosts_Adicionales.md).
7. Añade las [etiquetas](11_Etiquetas_Topologia.md) y ejecuta las [pruebas de la rúbrica](12_Guia_Verificacion_Rubrica.md).

Sustituye cada marcador entre comillas por el valor que corresponda a la interfaz o subred. Omite las comillas al introducirlo en Packet Tracer.
