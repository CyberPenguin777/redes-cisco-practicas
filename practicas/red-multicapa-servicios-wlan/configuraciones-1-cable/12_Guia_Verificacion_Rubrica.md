> **Plantilla base (interfaz gráfica):** sustituye los valores entre comillas por los de tu diseño, sin incluir las comillas.

# Guía de Validación y Verificación del Proyecto Final
**Propósito:** Proporcionar al alumno y al docente el conjunto exacto de comandos CLI y acciones en la GUI de Packet Tracer para comprobar de forma inequívoca que la red cumple con cada requisito de la rúbrica.

---

## 🔍 1. Verificación de Configuración Básica y Acceso Seguro (Tarea 3 y Tarea 13)

### A. Comprobar SSH y Datos Básicos en los Switches y Routers
Ejecuta en la CLI de cualquier switch o router:
```ios
! 1. Validar que el Hostname sea correcto
show running-config | include hostname

! 2. Validar que SSH versión 2 esté activo
show ip ssh

! 3. Validar los usuarios y privilegios configurados
show running-config | include username
! Debe mostrar: username "CONTRASEÑA" privilege 15 secret ...

! 4. Validar el mensaje de advertencia (Banner)
show running-config | begin banner motd
! Debe mostrar tu nombre y apellido (Pedro Cauich)
```

### B. Probar Conexión SSH desde la PC-Admin (VLAN 18)
1. Abre la **PC-Admin**, ve a **Desktop > Command Prompt**.
2. Intenta iniciar sesión remota a cualquiera de los switches:
   ```cmd
   ! Conectar al Switch Central
   ssh -l "CONTRASEÑA" "IP"
   
   ! Conectar al Switch de Acceso 1
   ssh -l "CONTRASEÑA" "IP"
   
   ! Conectar al Switch de Acceso 2
   ssh -l "CONTRASEÑA" "IP"
   ```
3. Ingresa la contraseña `"CONTRASEÑA"`. Debes acceder al modo privilegiado automáticamente (`#`).

---

## 🔍 2. Verificación de VLANs, SVI y STP (Tareas 4, 5 y 6)

### A. Comprobar VLANs Creadas y Nombradas
Ejecuta en cualquier Switch:
```ios
show vlan brief
```
*   **Resultado esperado:** Deben listarse las VLANs **18 (Admin)**, **19 (Farmacia)**, **20 (Consultorios)**, **21 (Server)** y **990 (Pedro_Cauich)** en estado `active`.

### B. Comprobar Direcciones IP (SVI) y Gateways
Ejecuta en los Switches:
```ios
show ip interface brief | exclude unassigned
```
*   **Resultado esperado:** La interfaz `Vlan18` debe mostrar `YES manual up up` con su IP correspondiente (SW-Central: `.196`, SW-LAN1: `.197`, SW-LAN2: `.198`).

### C. Verificar Puente Raíz de Spanning Tree (STP)
Ejecuta en **SW-CENTRAL**:
```ios
show spanning-tree vlan 18
```
*   **Resultado esperado:** En la sección "Root ID" debe aparecer el mensaje: **`This bridge is the root`** (debido a su prioridad 0).

---

## 🔍 3. Verificación de Enlaces Troncales y de Acceso (Tareas 7 y 8)

### A. Verificar Enlaces Troncales Activos
Ejecuta en cualquier Switch:
```ios
show interfaces trunk
```
*   **Resultado esperado:**
    *   Debe mostrar las interfaces en modo `on` (fuerzo), encapsulación `802.1q`, estado `trunking`.
    *   La **Native VLAN** debe ser la **18**.
    *   Las VLANs permitidas y activas deben ser la **18, 19, 20, 21**.

---

## 🔍 4. Verificación de Redundancia de Gateway (HSRP) (Tarea 9)

Ejecuta en los routers **R1** y **R2** para ver el estado de redundancia activa/reserva:
```ios
show standby brief
```
*   **Resultado esperado en R1 (Activo):**
    *   Todas las subinterfaces (`Gi0/0.18` a `Gi0/0.21`) deben mostrar su estado en **`Active`** (y el router standby como `172.16.18.x`).
*   **Resultado esperado en R2 (Standby):**
    *   Todas las subinterfaces deben mostrar su estado en **`Standby`** (y el router activo como `172.16.18.x`).

---

## 🔍 5. Verificación de Servidor DHCP y Asignación de IPs (Tareas 10 y 11)

### A. Verificar la Asignación DHCP en el Router
Ejecuta en **R1** (o R2 si simulas una caída de R1):
```ios
show ip dhcp binding
```
*   **Resultado esperado:** Mostrará la lista de direcciones IP entregadas a las PCs de Farmacia y Consultorios con sus respectivas direcciones MAC.

### B. Probar el comando DHCP en los Hosts Alámbricos
1. Entra a **PC-Farmacia** o **PC-Consultorios1**, ve a **Desktop > IP Configuration**.
2. Cambia a **Static** y regresa a **DHCP**.
3. Debe mostrar el mensaje: **`DHCP request successful`**.
4. Valida en la terminal con `ipconfig` que el gateway virtual asignado sea:
   * **PC-Farmacia:** `"IP"` (VLAN 19)
   * **PC-Consultorios1:** `"IP"` (VLAN 20)

---

## 🔍 6. Verificación de Seguridad en Puertos (Port Security) (Tarea 14)

### A. Comprobar Seguridad en SW-LAN1 (Sticky MAC)
Ejecuta en **SW-LAN1**:
```ios
show port-security interface FastEthernet0/10
```
*   **Resultado esperado:**
    *   `Port Security: Enabled`
    *   `Port Status: Secure-up`
    *   `Violation Mode: Restrict`
    *   `Max Mac Addresses: 2`
    *   `Sticky MAC Address: 1` (u 2 si ya aprendió la MAC de la PC).

### B. Comprobar Seguridad en SW-LAN2 (MAC Estática / Shutdown)
Ejecuta en **SW-LAN2**:
```ios
show port-security interface FastEthernet0/15
```
*   **Resultado esperado:**
    *   `Port Security: Enabled`
    *   `Violation Mode: Shutdown`
    *   `Last Source Address:Vlan: 0060.2F3E.0A12:20` (MAC de PC-Consultorios2 registrada de forma estática).

---

## 🔍 7. Verificación de Seguridad DHCP Snooping y DAI (Tarea 14)

### A. Comprobar DHCP Snooping
Ejecuta en cualquier Switch:
```ios
show ip dhcp snooping
```
*   **Resultado esperado:**
    *   `Switch DHCP snooping is enabled`
    *   `DHCP snooping is configured on vlan 18,19,20,21`
    *   En las interfaces troncales debe figurar: `Trusted: Yes`.

### B. Comprobar Dynamic ARP Inspection (DAI)
Ejecuta en cualquier Switch:
```ios
show ip arp inspection
```
*   **Resultado esperado:**
    *   `Source Mac Validation: Enabled`
    *   `Destination Mac Validation: Enabled`
    *   `IP Address Validation: Enabled`
    *   En las interfaces troncales debe figurar: `Trusted: Yes`.

---

## 🔍 8. Verificación de Servidor Único, WLC y AP (Tareas 15, 16, 17 y 18)

### A. Resolución DNS y Carga Web
1. Desde cualquier PC, entra al navegador (**Web Browser**).
2. Escribe `www.olam.com` y presiona **Go**.
3. **Resultado esperado:** Carga exitosa del portal web oscuro corporativo con el título **"OLAM ENTERPRISE"** y tu nombre de alumno.
4. En consola, ejecuta:
   ```cmd
   nslookup www.olam.com
   ```
   Debe responder el DNS `"IP"` resolviendo el dominio a esa misma IP.

### B. Autenticación Inalámbrica (RADIUS WPA2-Enterprise)
1. Comprueba que las dos Laptops estén conectadas al **LAP-1** mediante líneas punteadas.
2. Abre la consola en **Laptop 1** y ejecuta:
   ```cmd
   ipconfig
   ```
   * **Resultado esperado:** IP asignada por el WLC dentro del rango `"IP"` a `"IP"`.
3. Haz un ping al Servidor de Servicios:
   ```cmd
   ping "IP"
   ```
   Debe responder al 100%.
4. En la GUI de **WLC_OLAM** (accediendo por HTTPS en la PC-Admin: `https://"IP"`), navega a **MONITOR > Clients** para ver que los usuarios `user1` y `user2` están conectados de forma activa y segura.
