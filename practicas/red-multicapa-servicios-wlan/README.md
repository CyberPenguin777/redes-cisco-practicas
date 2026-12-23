# Red multicapa con servicios y acceso inalámbrico

Elige la guía que corresponda al cableado entre S1 y la controladora WLC_OLAM. Las dos variantes usan la VLAN 18 para administración y la 20 para los clientes inalámbricos.

| Conexión | Puertos de S1 | Pruebas |
|---|---|---|
| [Dos cables de acceso](configuraciones/0_Guia_General.md) | Fa0/6 para administración y Fa0/8 para datos | [Verificar la red](configuraciones/12_Guia_Verificacion_Rubrica.md) |
| [Un cable troncal](configuraciones-1-cable/0_Guia_General.md) | Fa0/6 para ambas VLAN | [Verificar la red](configuraciones-1-cable/12_Guia_Verificacion_Rubrica.md) |

![Topología de red multicapa con servicios y WLAN](img/topologia.png)

## Uso de las plantillas

Trabaja en la carpeta de la variante elegida. Los archivos de texto contienen los comandos de los switches y routers. El archivo `9_PC_Admin.txt` indica cómo configurar la estación de administración. Los archivos Markdown explican los pasos en la interfaz de Packet Tracer.

Sustituye los marcadores entre comillas por los valores del diseño y omite las comillas. En el comando `username`, introduce el nombre de la cuenta después de `username` y su contraseña después de `secret`, aunque la plantilla use el mismo marcador para ambos campos.

Antes de conectar los enlaces redundantes, revisa el modo de cada puerto y confirma que STP esté activo. Un bucle entre switches puede saturar la red con tráfico de difusión.
