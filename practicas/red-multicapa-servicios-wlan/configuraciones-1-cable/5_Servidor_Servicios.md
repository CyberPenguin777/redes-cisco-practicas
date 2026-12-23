# Servicios de red en Packet Tracer

Conecta `Servidor_Servicios` a `Fa0/20` de S1 en la VLAN 21. En **Desktop > IP Configuration**, selecciona **Static** y asigna una dirección libre de esa subred con máscara `255.255.255.192`. Usa la IP virtual de la VLAN 21 como puerta de enlace y la dirección del propio servidor como DNS.

## Portal de OLAM

En **Services > HTTP**, activa HTTP y HTTPS. Edita `index.html`, sustituye el contenido por el siguiente ejemplo y pulsa **Save**.

```html
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>OLAM Enterprise</title>
    <style>
        body { background: #0b0f19; color: #e2e8f0; font: 18px/1.5 Arial, sans-serif; margin: 8% }
        h1 { color: #38bdf8 }
    </style>
</head>
<body>
    <h1>OLAM Enterprise</h1>
    <p>Servidor de la VLAN 21</p>
    <p>Pedro Antonio Cauich Pat</p>
    <p>6.º C</p>
</body>
</html>
```

## Resolución de nombres

En **Services > DNS**, activa el servicio. En **Name**, escribe `www.olam.com`. Selecciona **A Record** y escribe la IP del servidor en **Address**. Pulsa **Add** y repite el procedimiento con `olam.com`.

Desde PC-Admin, abre el portal por IP y después por nombre. Si solo funciona la primera prueba, revisa los registros y el DNS configurado en PC-Admin.

## Autenticación con RADIUS

En **Services > AAA**, activa el servicio. Registra `WLC_OLAM` en **Network Configuration** con su dirección de administración en la VLAN 18. Selecciona **RADIUS** en **Server Type**, define una clave compartida en **Secret** y pulsa **Add**. Usa esa misma clave al [configurar la controladora](7_WLC_Configuracion.md).

En **User Setup**, crea las cuentas `user1` y `user2`. Asigna a cada una una contraseña de prueba y pulsa **Add** después de cada registro. Estas cuentas identifican a los usuarios de las laptops. La clave compartida identifica a la controladora ante el servidor.
