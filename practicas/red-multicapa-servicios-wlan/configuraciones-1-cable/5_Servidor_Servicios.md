> **Plantilla base (interfaz gráfica):** sustituye los valores entre comillas por los de tu diseño, sin incluir las comillas.

# Guía de Configuración: Servidor de Servicios Único (Interfaz GUI)
**Dispositivo:** Servidor_Servicios
**Ubicación física:** Conectado al puerto `Fa0/20` de `S1` (VLAN 21 - Servers)

**Dominio Corporativo:** `www.olam.com`

---

## 🛠️ Paso 1: Configuración de Direccionamiento IP Estático
1. Haz clic sobre el dispositivo **Servidor_Servicios** en Packet Tracer.
2. Ve a la pestaña **Desktop > IP Configuration**.
3. Ingresa los siguientes datos:
   * **IP Address:** `"IP"`
   * **Subnet Mask:** `"MASCARA"` (Subred /26)
   * **Default Gateway:** `"IP"` (IP Virtual HSRP de la subinterfaz `Gi0/0.21` de R1/R2)
   * **DNS Server:** `"IP"` (El servidor resolverá sus propias consultas DNS)

---

## 🌐 Paso 2: Configuración del Servicio HTTP/HTTPS (Servidor Web)
1. Dirígete a la pestaña **Services** (Servicios) del servidor.
2. Selecciona **HTTP** en el panel izquierdo.
3. Asegúrate de que tanto **HTTP** como **HTTPS** estén en **On**.
4. En la lista de archivos, busca `index.html` y haz clic en **edit** (editar).
5. Reemplaza el código HTML por el siguiente diseño premium para el portal de la empresa:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <meta charset="utf-8">
       <title>Portal Corporativo - OLAM</title>
       <style>
           body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #0b0f19; color: #e2e8f0; margin: 0; padding: 0; text-align: center; }
           .container { max-width: 800px; margin: 80px auto; padding: 40px; background: rgba(255, 255, 255, 0.03); border: 1px solid rgba(255, 255, 255, 0.08); border-radius: 16px; box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37); backdrop-filter: blur(8px); }
           h1 { color: #38bdf8; font-size: 3em; margin-bottom: 10px; font-weight: 700; text-shadow: 0 0 20px rgba(56, 189, 248, 0.3); }
           h2 { color: #94a3b8; font-weight: 400; margin-bottom: 30px; }
           .status-box { padding: 15px; background-color: rgba(16, 185, 129, 0.1); border: 1px solid rgba(16, 185, 129, 0.3); border-radius: 8px; color: #10b981; font-weight: bold; display: inline-block; margin-bottom: 30px; }
           p { font-size: 1.1em; line-height: 1.6; color: #cbd5e1; }
           .footer { margin-top: 50px; font-size: 0.9em; color: #64748b; border-top: 1px solid rgba(255,255,255,0.05); padding-top: 20px; }
       </style>
   </head>
   <body>
       <div "CONTRASEÑA"="container">
           <h1>OLAM ENTERPRISE</h1>
           <h2>Infraestructura de Red Segura y Redundante</h2>
           <div "CONTRASEÑA"="status-box">✓ Conexión Exitosa con el Servidor Único de Servicios</div>
           <p>Esta página web demuestra la funcionalidad completa de la redundancia HSRP, el enrutamiento RIPv2, el direccionamiento dinámico/estático y la resolución DNS corporativa del proyecto final.</p>
           <div "CONTRASEÑA"="footer">
               Proyecto Final - Conmutación y Enrutamiento<br>
               <strong>Alumno:</strong> Pedro Antonio Cauich Pat | <strong>Grupo:</strong> 6° "C"
           </div>
       </div>
   </body>
   </html>
   ```
6. Haz clic en el botón **Save** (Guardar) y confirma la sobreescritura.

---

## 🔍 Paso 3: Configuración del Servicio DNS
1. En la pestaña **Services**, selecciona **DNS** en el panel izquierdo.
2. **Service:** Selecciona el botón de radio **On** para activar la resolución DNS.
3. Agrega los siguientes registros de tipo A:

   ### Registro 1 (Con subdominio www)
   * **Name:** `www.olam.com`
   * **Type:** `A Record` (Registro de dirección IP)
   * **Address:** `"IP"`
   * Haz clic en **Add** (Agregar).

   ### Registro 2 (Dominio principal)
   * **Name:** `olam.com`
   * **Type:** `A Record`
   * **Address:** `"IP"`
   * Haz clic en **Add** (Agregar).

---

## 🔐 Paso 4: Configuración del Servicio AAA y RADIUS
1. En la pestaña **Services** (Servicios), selecciona **AAA** en el panel izquierdo.
2. **Service:** Selecciona el botón de radio **On** para activar el servicio.
3. En la sección **Network Configuration** (para registrar la controladora WLC), llena los siguientes campos:
   * **Client Name:** `WLC_OLAM`
   * **Client IP:** `"IP"` (IP de Administración del Wireless LAN Controller)
   * **Secret:** `"CONTRASEÑA"` (Contraseña/llave compartida)
   * **Server Type:** Selecciona `RADIUS` en el menú desplegable.
4. Haz clic en el botón **Add** (Agregar) para registrar a `WLC_OLAM`.

---

## 👥 Paso 5: Creación de Usuarios para Autenticación EAP (802.1X)
Debajo de la sección de clientes, en **User Setup**, crea las cuentas para los hosts inalámbricos (Laptops) que se conectarán a la red empresarial:

### Usuario 1 (De prueba)
* **Username:** `user1`
* **Password:** `user1Pass`
* Haz clic en **Add**.

### Usuario 2 (De prueba)
* **Username:** `user2`
* **Password:** `user2Pass`
* Haz clic en **Add**.

---

## 💻 Paso 6: Verificación de Servicios
* **Verificación de AAA:** Asegúrate de que el estado esté en **On** y que `WLC_OLAM` esté correctamente guardado con la IP `"IP"` y la clave `"CONTRASEÑA"`.
* **Verificación de DNS:** Asegúrate de que el DNS esté en **On** y que los registros de resolución apunten a la IP local `"IP"`.
* **Verificación Web:** Desde cualquier PC o laptop (como `PC-Admin`), abre el navegador, ingresa `www.olam.com` y comprueba que se despliegue el portal de OLAM Enterprise.
