# Conexión de LAP-1 y las laptops

## Registro del punto de acceso

Conecta `GigabitEthernet0` de LAP-1 a `Gi0/1` de S3. El puerto de S3 opera en modo de acceso en la VLAN 18. Comprueba en [la configuración de S3](3_SW-LAN2.txt) que el puerto tenga `ip dhcp snooping trust` e `ip arp inspection trust`.

En **Config > GigabitEthernet0**, selecciona **Static** y asigna una IP libre de la VLAN 18 con máscara `255.255.255.224`. Usa la puerta de enlace virtual de esa VLAN. En **WLC IP Address**, escribe la dirección de administración de WLC_OLAM. Espera a que la controladora registre LAP-1 antes de buscar la red desde las laptops.

## Acceso a OLAM_WIFI

Repite estos pasos en cada laptop.

1. En **Physical**, apaga el equipo. Retira el módulo Ethernet, inserta el adaptador **WPC300N** y enciende la laptop.
2. Abre **Desktop > PC Wireless > Profiles > New**. Asigna un nombre al perfil y entra en **Advanced Setup**.
3. Selecciona `OLAM_WIFI` y la opción **Obtain network settings automatically (DHCP)**.
4. Selecciona **WPA2-Enterprise**. Usa **PEAP** como tipo de EAP y **MS-CHAPv2** como protocolo interno.
5. Introduce `user1` en Laptop1 y `user2` en Laptop2, con la contraseña asignada a cada cuenta en el [servidor AAA](5_Servidor_Servicios.md). Pulsa **Next > Save** y selecciona **Connect** en el perfil.

## Comprobación

En **Desktop > Command Prompt**, ejecuta `ipconfig`. La dirección debe pertenecer al intervalo que reservaste en `Scope-VLAN20`. Comprueba la máscara /26 y la puerta de enlace de la VLAN 20.

Si la autenticación falla, revisa la cuenta y la clave compartida entre la controladora y RADIUS. Si la laptop se asocia pero no recibe dirección, comprueba la interfaz asignada a la WLAN y el intervalo DHCP. Por último, prueba `ping` con la IP del servidor y abre `www.olam.com` en **Web Browser**.
