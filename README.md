# Red empresarial segmentada con VLSM, HSRP, LACP y WLC

**Proyecto Final · Fundamentos de Enrutamiento (FE TI-202, 2026-C2)**
Instituto Tecnológico de las Américas (ITLA) · Centro de Excelencia de Redes y Seguridad · Prof. Onel Luis Pelegrino

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-Est%C3%A1tico-blue)
![HSRP](https://img.shields.io/badge/HSRP-v2-green)
![LACP](https://img.shields.io/badge/LACP-EtherChannel-orange)
![WLAN](https://img.shields.io/badge/WLAN-WPA2--Personal-purple)

Diseño, configuración y documentación de una red de campus en **Cisco Packet Tracer**: direccionamiento por VLSM, enrutamiento entre VLAN, redundancia de gateway con HSRP, agregación de enlaces con LACP, DHCP centralizado, red inalámbrica con controlador (WLC) y seguridad de switch.

> **Autora:** Lys Yanisell Quezada Oviedo · Matrícula 2026-0837 (prefijo de direccionamiento **X.X = 8.37**)

---

## Contenido

1. [Descripción](#descripción)
2. [Topología](#topología)
3. [Direccionamiento](#direccionamiento)
4. [Protocolos y tecnologías](#protocolos-y-tecnologías)
5. [Estructura del repositorio](#estructura-del-repositorio)
6. [Cómo reproducir el laboratorio](#cómo-reproducir-el-laboratorio)
7. [Verificación](#verificación)
8. [Seguridad implementada](#seguridad-implementada)
9. [Estado de las pruebas](#estado-de-las-pruebas)
10. [Lecciones aprendidas](#lecciones-aprendidas)
11. [Uso de IA y prompts](#uso-de-ia-y-prompts)
12. [Licencia](#licencia)

---

## Descripción

La red simula el entorno de una institución con varias áreas: servidores, empleados, finanzas, TI, docentes/estudiantes, académicos y acceso WiFi. Cada área se aísla en su propia VLAN y subred. Un router central (**R3-DHCP**) reparte direcciones y enruta hacia el ISP; un switch multicapa (**SMC1**) enruta entre las VLAN de la zona de servidores; y dos routers (**R1** y **R2**) dan redundancia de gateway con **HSRP** a la zona de docentes y académicos.

El detalle de qué resuelve cada parte está en [`docs/02-topologia.md`](docs/02-topologia.md).

## Topología

![Topología del proyecto](docs/imagenes/topologia.png)

```mermaid
graph TB
    subgraph NUCLEO["Núcleo"]
        ISP["ISP<br/>(no se configura)"]
        R3["R3-DHCP<br/>DHCP + rutas estáticas"]
    end
    subgraph IZQ["Zona Docentes / Académicos (VLAN 300, 500, 999)"]
        R1["R1<br/>HSRP Standby"]
        R2["R2<br/>HSRP Activo"]
        SW1["SW1<br/>Raíz secundario"]
        SW2["SW2<br/>Puente raíz"]
        PCAC["PC Académico"]
        PCDO["PC Docente"]
    end
    subgraph DER["Zona servidores, PCs y WiFi (VLAN 2 a 6)"]
        SMC1["SMC1<br/>Multicapa + SSH"]
        SW3["SW3"]
        SW4["SW4"]
        SRV["MAIL / DNS-WEB / FTP"]
        PCS["PCs Empleados,<br/>Finanzas y TI"]
        WLC["WLC"]
        AP1["AP-BIBLIOTECA"]
        AP2["AP-LOBBY"]
        LAP["Laptops<br/>Biblioteca, Corporativo, Campus"]
    end
    GOOGLE["Server Google<br/>8.8.8.0/24"] --- ISP
    ISP ---|"209.165.200.224/29"| R3
    R3 ---|"8.37.75.100/30"| R1
    R3 ---|"8.37.75.104/30"| R2
    R3 ---|"8.37.75.96/30"| SMC1
    R1 ---|"trunk"| SW1
    R2 ---|"trunk"| SW2
    SW1 ===|"EtherChannel 1 (LACP)"| SW2
    SW1 --- PCAC
    SW2 --- PCDO
    SMC1 ===|"EtherChannel 2 (LACP)"| SW3
    SMC1 ---|"trunk Gi1/0/24"| SW4
    SW3 --- SRV
    SW3 --- PCS
    SW4 ---|"Fa0/2"| AP1
    SW4 ---|"Fa0/3"| AP2
    SW4 ---|"Gig0/2"| WLC
    AP1 -.-|"Wi-Fi"| LAP
    AP2 -.-|"Wi-Fi"| LAP
```

## Direccionamiento

Prefijo base **8.37.x.x**. Las redes se calcularon con VLSM, de la que tiene más hosts a la que tiene menos.

| Red | VLAN | Hosts | Dirección | Máscara | Gateway |
|---|---|---|---|---|---|
| Docentes/Estudiantes | 300 | 1500 | 8.37.64.0/21 | 255.255.248.0 | 8.37.64.1 (HSRP) |
| WIFI | 6 (supuesta) | 350 | 8.37.72.0/23 | 255.255.254.0 | 8.37.72.1 |
| Empleados | 3 | 100 | 8.37.74.0/25 | 255.255.255.128 | 8.37.74.1 |
| Servidores | 2 | 64 | 8.37.74.128/25 | 255.255.255.128 | 8.37.74.129 |
| Finanzas | 4 | 25 | 8.37.75.0/27 | 255.255.255.224 | 8.37.75.1 |
| Académicos | 500 | 20 | 8.37.75.32/27 | 255.255.255.224 | 8.37.75.33 (HSRP) |
| Admin/Nativa | 999 (supuesta) | n/a | 8.37.75.128/27 | 255.255.255.224 | 8.37.75.129 (HSRP) |
| TI | 5 | 16 | 8.37.75.64/27 | 255.255.255.224 | 8.37.75.65 |
| P2P R3-SMC1 | n/a | 2 | 8.37.75.96/30 | 255.255.255.252 | n/a |
| P2P R3-R1 | n/a | 2 | 8.37.75.100/30 | 255.255.255.252 | n/a |
| P2P R3-R2 | n/a | 2 | 8.37.75.104/30 | 255.255.255.252 | n/a |
| R3-ISP | n/a | 6 | 209.165.200.224/29 | 255.255.255.248 | n/a |

El cálculo completo (método de saltos, HSRP, servidores y DHCP) está en [`docs/03-direccionamiento.md`](docs/03-direccionamiento.md) y en la hoja de cálculo [`excel/`](excel/).

## Protocolos y tecnologías

- **VLAN** con troncales 802.1Q y VLAN nativa distinta de la 1.
- **Enrutamiento entre VLAN**: SVI en el switch multicapa y router-on-a-stick (subinterfaces) en R1 y R2.
- **HSRP v2** en R1/R2, con R2 como router activo (prioridad 110) y preempt.
- **Rapid-PVST+** con SW2 como puente raíz de las VLAN 300, 500 y 999.
- **LACP**: EtherChannel 1 (SW1–SW2) y EtherChannel 2 (SMC1–SW3).
- **Enrutamiento estático**, con ruta por defecto hacia el ISP y rutas flotantes de respaldo (distancia administrativa 10).
- **DHCP centralizado** en R3, con `ip helper-address` en los gateways y option 43 para los APs.
- **Red inalámbrica**: WLC 3504, dos APs y tres perfiles WPA2-Personal.
- **SSH v2** solo en SMC1.

## Estructura del repositorio

```text
itla-fe-proyecto-final/
├── README.md
├── LICENSE
├── .gitignore
├── configs/
│   ├── configuracion-completa.txt      # Todo en un solo archivo (comandos + pasos manuales)
│   └── dispositivos/                   # Un archivo por equipo, en orden de pegado
│       ├── 01-R3-DHCP.txt
│       ├── 02-SMC1.txt
│       ├── 03-SW3.txt
│       ├── 04-SW4.txt
│       ├── 05-R1.txt
│       ├── 06-R2.txt
│       ├── 07-SW1.txt
│       └── 08-SW2.txt
├── docs/
│   ├── 01-requerimientos.md
│   ├── 02-topologia.md                 # Para qué sirve la topología
│   ├── 03-direccionamiento.md
│   ├── 04-despliegue-paso-a-paso.md
│   ├── 05-comandos-explicados.md       # Cada comando explicado
│   ├── 06-verificacion.md
│   ├── 07-troubleshooting.md
│   ├── 08-resumen-tecnico.md
│   └── imagenes/topologia.png
├── excel/
│   └── DIRECCIONAMIENTO_EXPLICADO_20260837_Lys_Quezada.xlsx
├── packet-tracer/
│   └── README.md                       # Aquí va el archivo .pkt
└── prompts/
    ├── README.md
    ├── historial-de-prompts.md
    └── plantillas-reutilizables.md
```

## Cómo reproducir el laboratorio

1. Abre tu archivo `.pkt` de la topología (ver [`packet-tracer/README.md`](packet-tracer/README.md)).
2. Pega las configuraciones en este orden, desde la CLI de cada equipo: **R3-DHCP → SMC1 → SW3 → SW4 → R1 → R2 → SW1 → SW2**. Los archivos están en [`configs/dispositivos/`](configs/dispositivos/).
3. En **SMC1**, pega hasta `crypto key generate rsa`, escribe `1024` a mano y sigue con el resto cuando aparezca `SMC1(config)#`.
4. Configura a mano los servidores, las PCs (DHCP) y el WLC. El detalle está en [`docs/04-despliegue-paso-a-paso.md`](docs/04-despliegue-paso-a-paso.md).
5. Guarda cada equipo con `write memory` y el archivo `.pkt`.

## Verificación

Resumen de comprobaciones (lista completa en [`docs/06-verificacion.md`](docs/06-verificacion.md)):

| Equipo | Comando | Resultado esperado |
|---|---|---|
| R3-DHCP | `show ip interface brief` | 4 enlaces en up/up |
| R3-DHCP | `show ip dhcp pool` | 6 pools |
| R1 / R2 | `show standby brief` | R2 en Active, R1 en Standby |
| SW1 / SW2 | `show etherchannel summary` | Po1 (SU) |
| SMC1 / SW3 | `show etherchannel summary` | Po2 (SU) |
| SW2 | `show spanning-tree vlan 300` | "This bridge is the root" |
| SMC1 | `show ip ssh` | SSH Enabled, versión 2.0 |
| WLC | MONITOR > Access Point Summary | 2 APs Up |

## Seguridad implementada

| Amenaza | Medida |
|---|---|
| Acceso al equipo | `enable secret`, contraseñas de consola, `exec-timeout`, SSH v2 con usuarios locales (solo SMC1) |
| Direcciones MAC | `port-security` con máximo 2 MAC, violación `shutdown` y `sticky` |
| Ataques de VLAN | VLAN nativa distinta de la 1, `switchport nonegotiate`, VLAN permitidas por troncal, puertos sin uso apagados en VLAN 7 |
| Ataques de DHCP | DHCP Snooping en la VLAN 6 con puertos confiables y límite de tasa en los APs |
| Ataques de STP | PortFast con BPDU Guard y Root Guard en puertos hacia la periferia |

Excepción documentada: el puerto del WLC en SW4 (Gig0/2) permite hasta 5 MAC, porque por él pasan las MAC de los clientes inalámbricos y con 2 el puerto se apagaba (ver [troubleshooting](docs/07-troubleshooting.md)).

## Estado de las pruebas

<!-- EDITAR: ajusta esta tabla con el resultado final de tus pruebas -->

| Prueba | Estado |
|---|---|
| Enlaces P2P, rutas estáticas y DHCP en R3 | ✅ Verificado |
| Pool WIFI entrega IP a laptops (ej. 8.37.72.23) | ✅ Verificado |
| WLC configurado y 2 APs registrados | ✅ Verificado |
| Red inalámbrica Corporativos | ✅ Verificado |
| Red inalámbrica Campus | 🔲 Por verificar |
| Red inalámbrica Biblioteca | ⚠️ Pendiente |
| HSRP, EtherChannel, puente raíz, SSH, port-security y pings | 🔲 Por verificar |

## Lecciones aprendidas

Resumen de los problemas encontrados (detalle en [`docs/07-troubleshooting.md`](docs/07-troubleshooting.md)):

- La *option 43* se acepta como `option 43 ip <IP-del-WLC>` en Packet Tracer; el formato `hex` dio error.
- Un puerto con `port-security maximum 2` hacia el WLC se apaga cuando pasan más de 2 MAC de clientes inalámbricos.
- Conviene pegar `crypto key generate rsa` aparte y responder `1024` a mano.
- Las laptops deben usar **WPA2-PSK** (no WPA-PSK) y el SSID exacto de la WLAN.
- Un AP solo puede pertenecer a un grupo de AP.
- No poner Root Guard en el puerto que mira hacia el puente raíz.

## Uso de IA y prompts

Este proyecto se apoyó en un asistente de IA para revisar configuraciones, documentar y depurar. Los prompts usados están en [`prompts/`](prompts/). La configuración final se probó y ajustó manualmente en Packet Tracer.

## Licencia

Distribuido bajo licencia MIT. Ver [`LICENSE`](LICENSE).

---

**Contacto:** [TU-USUARIO en GitHub] · <!-- EDITAR: correo o LinkedIn -->
