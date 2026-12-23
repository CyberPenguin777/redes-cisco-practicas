# Controladora WLC_OLAM con dos enlaces de acceso

Conecta GigabitEthernet1 a Fa0/6 de S1 para la administración y GigabitEthernet2 a Fa0/8 para los datos. Configura ambos puertos de S1 en modo de acceso, el primero en la VLAN 18 y el segundo en la 20.

## Acceso inicial

1. En la WLC-2504, abre **Config > Management**. Asigna una IP de la VLAN 18 con máscara `255.255.255.224`. Usa la IP virtual de esa VLAN como puerta de enlace y la del servidor de servicios como DNS.
2. Desde PC-Admin, abre **Desktop > Web Browser**. Escribe `https://` seguido de la IP de administración. Si ya completaste el asistente, inicia sesión y revisa la interfaz de clientes.
3. En el asistente crea la cuenta `admin` y define su contraseña. Escribe `WLC_OLAM` en **System Name**. Repite los datos de administración y deja **Management VLAN ID** en `0` para recibir las tramas sin etiqueta.
4. Pulsa **Next** y crea `OLAM_WIFI` con **WPA2 Personal** y una clave temporal. En **Virtual IP** escribe `1.1.1.1`. Pulsa **Apply/Save** y vuelve a iniciar sesión después del reinicio.

## Interfaz de clientes

En **Controller > Interfaces > New**, escribe `VLAN20` en **Interface Name**. Asigna `0` a **VLAN Id** y pulsa **Apply**. En la interfaz recién creada selecciona **Port Number** `2` y comprueba que **VLAN identifier** sea `0`.

Asigna una IP fija de la VLAN 20 con máscara `255.255.255.192`. Usa la IP virtual de HSRP de esa subred como puerta de enlace. En **Primary DHCP Server**, indica la dirección de administración de la controladora y pulsa **Apply**.

## Direcciones para las laptops

1. Activa **Enable DHCP Proxy** en **Controller > Advanced > DHCP**.
2. Abre **Internal DHCP Server > DHCP Scope > New**. Escribe `Scope-VLAN20` y pulsa **Apply**.
3. En **Pool Start Address** y **Pool End Address** delimita un intervalo libre de la VLAN 20. Excluye las direcciones fijas y las que distribuyen R1 y R2.
4. Completa **Network** y **Netmask** con la red y su máscara /26. En **Default Routers** indica la IP virtual de la VLAN 20. En **DNS Servers** escribe la IP del servidor de servicios. Selecciona **Enabled** y pulsa **Apply**.

## Autenticación de OLAM_WIFI

En **Security > RADIUS > Authentication > New**, registra la IP del [servidor AAA](5_Servidor_Servicios.md) y el puerto `1812`. Escribe la clave compartida en **Shared Secret** y confírmala. Activa el servidor y pulsa **Apply**.

Abre **WLANs** y edita `OLAM_WIFI` para sustituir la clave temporal por autenticación individual.

1. En **General**, activa la red y selecciona `VLAN20` en **Interface/Interface Group**.
2. En **Security > Layer 2**, selecciona **WPA+WPA2**. Activa **WPA2 Policy** con cifrado AES. En **Auth Key Mgmt**, deja marcada únicamente la opción **802.1X**.
3. En **Security > AAA Servers**, selecciona el servidor RADIUS en **Server 1**. Pulsa **Apply** y luego **Save Configuration**.

[Conectar el punto de acceso y las laptops](8_AP_y_Clientes.md)
