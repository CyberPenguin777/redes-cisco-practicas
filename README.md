# Plantillas de conmutación y enrutamiento en redes de datos

Este repositorio reúne plantillas base de configuración CLI y guías breves para prácticas de redes. Cada archivo evita direcciones, VLAN, puertos y contraseñas listas para copiar; el estudiante adapta los parámetros a su propio esquema.

## Escenarios

```text
redes-cisco-practicas/
├── herramientas/
│   └── subnetting-web/
└── practicas/
    ├── infraestructura-vlan-puertos/  # Diseño base con VLAN y asignación de puertos
    ├── vlan-enrutamiento-basico/      # Conmutación básica, VLAN y enrutamiento inter-VLAN
    ├── seguridad-capa-2/              # Seguridad en capa 2 sobre switches
    └── red-multicapa-servicios-wlan/  # Red multicapa con servicios e inalámbrico (WLC y AP)
```

### 1. Diseño base con VLAN y asignación de puertos
Carpeta: `practicas/infraestructura-vlan-puertos/`  
Referencia visual con topología limpia, segmentación por VLAN y distribución de puertos.

![Topología de infraestructura con VLAN y puertos](practicas/infraestructura-vlan-puertos/img/topologia.png)

### 2. Conmutación básica, VLAN y enrutamiento inter-VLAN
Carpeta: `practicas/vlan-enrutamiento-basico/`  
Topología jerárquica con un router y tres switches. Incluye plantillas para el router principal y los switches de distribución y acceso.

![Topología de conmutación básica y enrutamiento inter-VLAN](practicas/vlan-enrutamiento-basico/img/topologia.png)

### 3. Seguridad en capa 2 sobre switches
Carpeta: `practicas/seguridad-capa-2/`  
Configuraciones enfocadas en endurecimiento de switches (`SW-CENTRAL`, `SW-LAN1`, `SW-LAN2`).

![Topología de seguridad en capa 2](practicas/seguridad-capa-2/img/topologia.png)

### 4. Red multicapa con servicios y acceso inalámbrico
Carpeta: `practicas/red-multicapa-servicios-wlan/`  
Diseño integrado que combina conmutación, enrutamiento, servidor de servicios y red inalámbrica mediante WLC y puntos de acceso. Contiene una variante con enlace troncal único en `configuraciones-1-cable/`.

![Topología de red multicapa con servicios y WLAN](practicas/red-multicapa-servicios-wlan/img/topologia.png)

## Cómo usar las plantillas

1. Calcula a mano las subredes, máscaras, *gateways* y rangos de direcciones de tu topología.
2. En cada archivo `.txt`, los datos variables (IP, máscara, ID de VLAN, puerto, contraseña) se escriben entre comillas como marcador. Sustituye cada valor **sin incluir las comillas** al pasarlo a la CLI.
3. Carga los comandos por equipo desde `enable` → `configure terminal`.
4. Comprueba conectividad y tablas con `show vlan brief`, `show ip interface brief` y `show ip route`.

> **Advertencia sobre modos troncales y bucles:** verifica los enlaces en modo `trunk` y `access` antes de activar puertos redundantes. Si tres o más switches forman un triángulo sin Spanning Tree (STP) activo o con modos mal definidos, se produce una tormenta de *broadcast* que satura la red.

## Calculadora web de subneteo

Acceso en línea: [Calculadora VLSM (GitHub Pages)](https://cyberpenguin777.github.io/redes-cisco-practicas/herramientas/subnetting-web/index.html)  
Código fuente en `herramientas/subnetting-web/index.html`.

> **Aviso académico:** en los primeros semestres se solicita calcular el subneteo de forma manual (conversión binaria, prefijo `/n`, dirección de red, rango útil y *broadcast*). Si tu curso exige ese procedimiento, usa esta calculadora únicamente para verificar tus propios resultados. El autor queda exento de cualquier consecuencia académica; cada instructor define sus criterios de evaluación.
