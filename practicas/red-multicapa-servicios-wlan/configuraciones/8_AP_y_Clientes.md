> **Plantilla base (interfaz gráfica):** sustituye los valores entre comillas por los de tu diseño, sin incluir las comillas.

# Guía de Configuración: Access Point y Laptops Inalámbricas
**Dispositivos:** Lightweight Access Point (LAP-1) y Laptops de los usuarios finales (Laptop 1 y Laptop 2)

**Dominio / SSID:** `OLAM_WIFI` (VLAN 20)

---

## 📡 Paso 1: Configurar el Lightweight Access Point (LAP-1)
El Access Point ligero se encarga de recibir las señales de los hosts inalámbricos y enviarlas al WLC mediante un túnel CAPWAP.

1. Conecta el puerto `GigabitEthernet0` de **LAP-1** al puerto `GigabitEthernet0/1` de **S3**. 
   *(¡CRÍTICO!: Asegúrate de que el puerto Gi0/1 en S3 esté configurado en modo ACCESO en la VLAN 18 y tenga los comandos `ip dhcp snooping trust` e `ip arp inspection trust`, o de lo contrario el túnel CAPWAP será bloqueado).*
2. Haz clic sobre **LAP-1** en Packet Tracer.
3. Ve a la pestaña **Config > GigabitEthernet0**.
4. Para asegurar que se asocie correctamente con la controladora WLC_OLAM en Packet Tracer, configura su direccionamiento IP de forma estática en la VLAN 18 (Admin):
   * **IP Configuration:** Selecciona **Static**.
   * **IP Address:** `"IP"`
   * **Subnet Mask:** `"MASCARA"` (Máscara /27)
   * **Gateway:** `"IP"` (IP Virtual HSRP del Router R1/R2)
   * **DNS Server:** `"IP"` (IP del Servidor de Servicios Único)
   * **WLC IP Address:** `"IP"` (IP de administración de `WLC_OLAM`)
5. Espera unos segundos a que la luz de enlace pase de naranja a verde en el simulador. El AP se registrará automáticamente en el WLC.

---

## 💻 Paso 2: Reemplazo de Tarjeta de Red en las Laptops
Antes de configurar la conexión, ambas laptops (`Laptop1` y `Laptop2`) deben tener instalada la tarjeta de red inalámbrica compatible. **Repite este proceso en ambos equipos:**

1. Haz clic sobre la **Laptop** en Packet Tracer.
2. En la pestaña **Physical** (Física):
   * Localiza el botón de encendido/apagado en el lateral de la laptop y **haz clic para apagarla** (el led verde se apagará).
   * Arrastra la interfaz Ethernet de red cableada instalada por defecto hacia el panel de módulos izquierdo para quitarla.
   * Busca en la lista de módulos de la izquierda el módulo **WPC300N** (interfaz inalámbrica).
   * Arrastra el módulo **WPC300N** hacia la ranura vacía de la laptop.
   * Haz clic de nuevo en el botón de encendido de la laptop para **volver a encenderla** (el led verde se prenderá).

---

## 📶 Paso 3: Configurar el Perfil de Conexión Inalámbrica en las Laptops
Una vez encendidas las laptops con su tarjeta de red lista, se configurará la conexión WPA2-Enterprise. **Repite los siguientes pasos en ambos equipos:**

1. En la laptop, ve a la pestaña **Desktop** (Escritorio).
2. Abre la aplicación **PC Wireless**.
3. Dirígete a la pestaña **Profiles** (Perfiles) y haz clic en **New** (Nuevo).
4. Escribe un nombre para el perfil, por ejemplo: `OLAM_WIFI` y haz clic en **OK**.
5. Selecciona el botón **Advanced Setup** (Configuración Avanzada).
6. **Wireless Network Name (SSID):** Selecciona el SSID `OLAM_WIFI` de la lista de redes detectadas (o escríbelo manualmente) y haz clic en **Next**.
7. **Network Settings:** Asegúrate de que esté marcado **Obtain network settings automatically (DHCP)** y haz clic en **Next**.
8. **Security:** Selecciona el botón de radio **WPA2-Enterprise** y haz clic en **Next**.
9. **802.1x Security Settings:** Configura las credenciales registradas en el Servidor AAA:
   * **EAP Type:** Selecciona `PEAP`.
   * **Tunnelled Protocol:** Selecciona `MS-CHAPv2`.
   * **Login Name:**
     * Para la **Laptop 1**: escribe `user1`
     * Para la **Laptop 2**: escribe `user2`
   * **Password:**
     * Para la **Laptop 1**: escribe `user1Pass`
     * Para la **Laptop 2**: escribe `user2Pass`
   * Haz clic en **Next**.
10. Haz clic en el botón **Save** (Guardar) para confirmar los cambios.
11. En la pestaña **Profiles**, selecciona el perfil creado y haz clic en **Connect** (Conectar).

---

## 🔍 Paso 4: Verificación de Conectividad Inalámbrica
1. Al cabo de unos segundos, se dibujará una línea punteada que conecta las Laptops con el Access Point en el área de trabajo de Packet Tracer.
2. Abre la consola de comandos de cualquiera de las laptops (**Command Prompt**).
3. Ejecuta el comando `ipconfig` para verificar que la laptop recibió direccionamiento DHCP dinámico provisto por `WLC_OLAM` dentro del rango de subred de la VLAN 20:
   * Debe tener una IP en el rango: `"IP"` a `"IP"`.
   * Máscara: `"MASCARA"`.
   * Gateway: `"IP"` (IP Virtual HSRP).
4. Ejecuta un ping hacia el servidor Web de la red: `ping "IP"`. Deberá responder exitosamente.
5. Abre el navegador **Web Browser** de la laptop y accede a `www.olam.com` para comprobar la carga del portal web corporativo.
