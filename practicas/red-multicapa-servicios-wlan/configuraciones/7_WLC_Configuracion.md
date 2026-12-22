# Guía de Configuración: Wireless LAN Controller (WLC_OLAM - Interfaz Web GUI)
**Dispositivo:** WLC-2504 (Controlador Inalámbrico, renombrado en la topología como `WLC_OLAM`)
**Ubicación física (Workaround para Bug de Packet Tracer):**
* Puerto `GigabitEthernet1` de la WLC conectado al puerto `Fa0/6` de `S1` (Acceso VLAN 18).
* Puerto `GigabitEthernet2` de la WLC conectado al puerto `Fa0/8` de `S1` (Acceso VLAN 20).
**Alumno:** Pedro Antonio Cauich Pat

---

## 💻 Paso 1: Configurar la IP de Administración en el WLC
1. Haz clic sobre el **WLC_OLAM** en Packet Tracer.
2. Ve a la pestaña **Config > Management**.
3. Ingresa los parámetros de red correspondientes a la VLAN 18 (Admin):
   * **IP Address:** `172.16.18.200`
   * **Subnet Mask:** `255.255.255.224` (Subred /27)
   * **Default Gateway:** `172.16.18.193` (IP Virtual HSRP en R1/R2)
   * **DNS Server:** `172.16.18.132`

---

## 🌐 Paso 2: Acceso a la Interfaz Web GUI del WLC
1. Abre la **PC-Admin** (o laptop configurada en la VLAN 18).
2. Abre la aplicación **Web Browser** en el escritorio.
3. Escribe la dirección de administración del WLC: `https://172.16.18.200` y presiona **Go**.
4. **Si la WLC es nueva**, aparecerá el Asistente Inicial. Llena estos datos obligatorios:
   * **Admin Account:** `admin` | **Password:** `Cisco123`
   * **System Name:** `WLC_OLAM`
   * **Management IP Address:** `172.16.18.200` | **Subnet Mask:** `255.255.255.224` | **Default Gateway:** `172.16.18.193`
   * **Management VLAN ID:** `0` (¡IMPORTANTE! Siempre debe ser 0. Si le pones 18 o cualquier otro número, el simulador corrompe la WLC irremediablemente).
   * Haz clic en **Next**.
   * **Network Name:** `OLAM_WIFI`
   * **Security:** `WPA2 Personal`, Passphrase: `cisco123`
   * **Virtual IP:** `1.1.1.1`
   * Dale a **Next**, **Apply/Save** y espera a que la WLC se reinicie (usa Fast Forward Time).
   * Vuelve a entrar a `https://172.16.18.200`.
5. Haz clic en **Login** e inicia sesión:
   * **Username:** `admin1`
   * **Password:** `cisco123`

---

## 🔌 Paso 3: Crear la Interfaz VLAN 20 para Clientes Inalámbricos
1. En el menú superior de la interfaz web, ve a la sección **CONTROLLER** (Controlador).
2. En el panel izquierdo, selecciona **Interfaces**.
3. Haz clic en el botón **New...** (Nuevo) en la parte superior derecha.
4. Ingresa los siguientes datos:
   * **Interface Name:** `VLAN20`
   * **VLAN Id:** `0` (¡IMPORTANTE! Ponle 0 para evadir el bug de etiquetas del simulador)
   * Haz clic en **Apply** (Aplicar).
5. En la configuración detallada de la interfaz `VLAN20`, llena los campos correspondientes a la subred de Consultorios:
   * **Port Number:** `2` (Se usa el segundo cable físico hacia el switch)
   * **VLAN identifier:** `0`
   * **IP Address:** `172.16.18.4` (IP estática para `WLC_OLAM` en la VLAN 20)
   * **Netmask:** `255.255.255.192` (Máscara /26)
   * **Gateway:** `172.16.18.1` (IP Virtual HSRP del router para la VLAN 20)
   * **Primary DHCP Server:** `172.16.18.200` (Se usa la propia IP de la WLC para que reparta su DHCP interno)
6. Haz clic en **Apply** y luego en **OK** para confirmar el reinicio de la interfaz.

---

## 🔧 Paso 4: Crear el Servidor DHCP Interno en el WLC
1. Ve al menú superior **CONTROLLER**.
2. En el panel izquierdo, asegúrate de que en **Advanced > DHCP** esté marcada la casilla **Enable DHCP Proxy**.
3. En el menú izquierdo, expande **Internal DHCP Server** y haz clic en **DHCP Scope**.
4. Haz clic en **New...**
5. En **Scope Name** escribe `Scope-VLAN20` y dale a **Apply**.
6. Haz clic sobre el nombre `Scope-VLAN20` en la lista para editarlo y llena los datos:
   * **Pool Start Address:** `172.16.18.40`
   * **Pool End Address:** `172.16.18.60`
   * **Network:** `172.16.18.0`
   * **Netmask:** `255.255.255.192`
   * **Default Routers:** `172.16.18.1`
   * **DNS Servers:** `172.16.18.132`
   * **Status:** Cambia a **Enabled**.
7. Haz clic en **Apply**.

---

## 🔒 Paso 5: Registrar el Servidor RADIUS en el WLC
1. Ve a la sección **SECURITY** (Seguridad) del menú superior.
2. Selecciona **RADIUS > Authentication** en el menú de la izquierda.
3. Haz clic en el botón **New...** en la parte superior derecha.
4. Rellena los datos para conectar con el Servidor AAA:
   * **Server IP Address:** `172.16.18.132` (IP del Servidor de Servicios Único)
   * **Shared Secret:** `cisco123` (Contraseña secreta compartida)
   * **Confirm Shared Secret:** `cisco123`
   * **Port:** `1812`
   * **Server Status:** Selecciona **Enabled**.
5. Haz clic en **Apply** (Aplicar) en la esquina superior derecha.

---

## 📶 Paso 6: Configurar y Asegurar la WLAN Empresarial (WPA2-Enterprise)
1. Ve a la sección **WLANs** del menú superior.
2. Como ya creaste la red `OLAM_WIFI` en el asistente inicial, no necesitas crearla de nuevo. Haz clic en el número **`1`** (de color azul) debajo de la columna **WLAN ID** para editarla.
3. En la configuración detallada de la WLAN, aplica los siguientes cambios:
   * **General:**
     * **Status:** Marca la casilla **Enabled** (Habilitado).
     * **Interface/Interface Group:** Selecciona `VLAN20` (¡IMPORTANTE! Si se creó por asistente dirá `management`, cámbialo a `VLAN20`).
   * **Security > Layer 2:**
     * **Layer 2 Security:** Selecciona `WPA+WPA2`
     * **WPA+WPA2 Parameters:** Marca la casilla **WPA2 Policy** y en WPA2 Encryption selecciona **AES**.
     * **Auth Key Mgmt (AKM):** Marca únicamente la casilla **802.1X**.
   * **Security > AAA Servers:**
     * **Authentication Servers:** En Server 1 selecciona la dirección IP `172.16.18.132` en el puerto `1812`.
5. Haz clic en **Apply** en la esquina superior derecha para activar los cambios.
6. Haz clic en **Save Configuration** (Guardar Configuración) en el menú principal del WLC para hacer persistente la configuración.
