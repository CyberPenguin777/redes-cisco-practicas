# Guía de Configuración: Hosts Adicionales (Farmacia, Consultorios y Laptops Inalámbricas)
**Asignatura:** Conmutación y enrutamiento de redes de datos
**Alumno:** Pedro Antonio Cauich Pat
**Dominio Corporativo:** `www.olam.com`

---

## ⚕️ 1. Hosts Farmacia (VLAN 19 - Datos)
* **Ubicación física:** 
  * **PC-Farmacia1:** Conectado al puerto `Fa0/10` de **SW-LAN1**.
  * **PC-Farmacia2:** Conectado al puerto `Fa0/11` de **SW-LAN1**.
* **Tipo de Direccionamiento:** Dinámico (DHCP).

### Pasos de Configuración en Packet Tracer (Repetir en ambas PCs):
1. Haz clic sobre el dispositivo **PC-Farmacia1** (o **PC-Farmacia2**).
2. Ve a la pestaña **Desktop > IP Configuration**.
3. Selecciona la opción **DHCP**.
4. El simulador solicitará la dirección IP al servidor DHCP de R1/R2.
5. **Verificación de parámetros asignados:**
   * **IP Address:** En el rango `172.16.18.75` a `172.16.18.126` (Subred /26).
   * **Subnet Mask:** `255.255.255.192`
   * **Default Gateway:** `172.16.18.65` (IP Virtual HSRP).
   * **DNS Server:** `172.16.18.132` (Servidor de Servicios).

---

## 🩺 2. Host Consultorios 1 (VLAN 20 - Datos)
* **Ubicación física:** Conectado al puerto `Fa0/16` de **SW-LAN2**.
* **Tipo de Direccionamiento:** Dinámico (DHCP).

### Pasos de Configuración:
1. Haz clic sobre la **PC-Consultorios1**.
2. Ve a la pestaña **Desktop > IP Configuration**.
3. Selecciona la opción **DHCP**.
4. **Verificación de parámetros asignados:**
   * **IP Address:** En el rango `172.16.18.10` a `172.16.18.62` (Subred /26).
   * **Subnet Mask:** `255.255.255.192`
   * **Default Gateway:** `172.16.18.1` (IP Virtual HSRP).
   * **DNS Server:** `172.16.18.132`.

---

## 🩺 3. Host Consultorios 2 (VLAN 20 - Con Seguridad Port-Security Estática)
* **Ubicación física:** Conectado al puerto `Fa0/15` de **SW-LAN2**.
* **Tipo de Direccionamiento:** Dinámico (DHCP) o Estático.
* **Requisito Crítico:** El puerto del switch está bloqueado para la dirección MAC estática `0060.2F3E.0A12`. Debes forzar esta dirección en la PC para evitar que el puerto entre en estado `Secure-shutdown` (Luz roja).

### Pasos de Configuración en Packet Tracer:
1. Haz clic sobre la **PC-Consultorios2**.
2. Ve a la pestaña **Config > FastEthernet0** en la barra lateral.
3. En el campo **MAC Address**, borra la que se genera automáticamente y escribe de forma manual la dirección registrada en el switch:
   * **MAC Address:** `0060.2F3E.0A12`
4. Dirígete a la pestaña **Desktop > IP Configuration**.
5. Selecciona la opción **DHCP** (o si decides usar estática, configúrala como: IP `172.16.18.15`, Máscara `255.255.255.192`, Gateway `172.16.18.1`, DNS `172.16.18.132`).
6. **Verificación:** Si el puerto de `SW-LAN2` se apaga (se pone en rojo), entra a la CLI del switch y ejecuta:
   ```bash
   interface FastEthernet0/15
   shutdown
   no shutdown
   ```
   Esto restablecerá el puerto tras haber corregido la dirección MAC en el host.

---

## 💻 4. Laptops Inalámbricas 1 y 2 (VLAN 20 - Inalámbrico Corporativo)
* **Ubicación física:** Conexión inalámbrica al **LAP-1** (VLAN 20).
* **Tipo de Direccionamiento:** Dinámico (DHCP del WLC).

### Pasos de Configuración en Packet Tracer:
1. Asegúrate de haber instalado el módulo de red inalámbrica **WPC300N** en la ranura física de ambas laptops.
2. Abre la laptop, ve a **Desktop > PC Wireless**.
3. En la pestaña **Profiles**, crea un nuevo perfil y selecciona **Advanced Setup**.
4. Sigue el asistente:
   * **SSID:** `Empresa_WiFi`
   * **IP Settings:** DHCP.
   * **Security:** WPA2-Enterprise (802.1X).
   * **EAP-Type:** `PEAP` | **Tunnelled Protocol:** `MS-CHAPv2`.
   * **Credenciales (RADIUS):**
     * **Laptop 1:** Usuario `user1` / Contraseña `user1Pass`.
     * **Laptop 2:** Usuario `user2` / Contraseña `user2Pass`.
5. Haz clic en **Save** y luego en **Connect**.
6. **Verificación:** Ambos equipos recibirán direccionamiento en el rango `172.16.18.10` - `172.16.18.50` y podrán comunicarse con la red.

---

## 🧪 5. Pruebas de Diagnóstico Cruzado (Cualquier Host)
Una vez configurados los hosts, abre la consola (**Command Prompt**) en cualquiera de ellos y ejecuta las siguientes pruebas de conectividad total:

```cmd
! 1. Probar conectividad con la IP Virtual HSRP (Gateway de la subred)
ping 172.16.18.1  (o 172.16.18.65 si estás en VLAN 19)

! 2. Probar conectividad con el Servidor Web corporativo
ping 172.16.18.132

! 3. Verificar que el servidor DNS resuelva el dominio
nslookup www.olam.com

! 4. Verificar que se pueda resolver y cargar la página web corporativa en el navegador
(Escribir www.olam.com en la pestaña Web Browser)
```
