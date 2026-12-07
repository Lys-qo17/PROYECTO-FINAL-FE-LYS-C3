# Para qué sirve esta topología

## Resumen

Es el diseño de una red de campus pequeña, pensada como la de una institución educativa con áreas administrativas, académicas, servidores y WiFi. Resuelve cuatro necesidades: **segmentar** (cada área aislada), **escalar** (cada red con el tamaño justo), **no depender de un solo equipo** (redundancia) y **proteger** el acceso.

![Topología](imagenes/topologia.png)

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

## Las tres zonas

### Núcleo: R3-DHCP e ISP
R3 es el punto central. Tiene un enlace punto a punto con cada router (R1, R2 y SMC1) y la salida hacia el ISP.
- **Servidor DHCP:** reparte la IP, el gateway y el DNS a todas las redes. Así las PCs y los APs no se configuran a mano.
- **Rutas estáticas:** sabe llegar a cada red por el camino correcto.
- **Ruta por defecto:** todo lo que no conoce sale hacia el ISP.

### Zona izquierda: Docentes y Académicos (VLAN 300, 500, 999)
- **R1 y R2** hacen *router-on-a-stick*: un solo cable hacia el switch con una subinterfaz por VLAN.
- **HSRP** comparte una IP virtual como gateway. Si el router activo (R2) falla, R1 toma el control sin que las PCs cambien nada.
- **SW1 y SW2** se unen con un **EtherChannel LACP**: dos cables que funcionan como un solo enlace, con más ancho de banda y tolerancia a fallos. **SW2 es el puente raíz** de STP para esas VLAN.

### Zona derecha: servidores, PCs y WiFi (VLAN 2 a 6)
- **SMC1** (switch multicapa) enruta entre las VLAN con interfaces SVI. Es el único equipo con **SSH** para administración remota.
- **SW3** conecta los servidores (MAIL, DNS-WEB, FTP) y las PCs de Empleados, Finanzas y TI, unido a SMC1 por otro EtherChannel LACP.
- **SW4** conecta los dos **APs** y el **WLC**. El controlador gestiona las tres redes inalámbricas, y cada AP muestra solo las que le corresponden.

## Por qué cada decisión de diseño

| Decisión | Qué problema resuelve |
|---|---|
| VLAN por área | Aísla el tráfico y reduce el dominio de broadcast |
| VLSM | Cada red lleva solo las direcciones que necesita |
| HSRP en R1/R2 | El gateway de docentes y académicos no es un punto único de falla |
| EtherChannel (LACP) | Más ancho de banda y respaldo entre switches |
| Puente raíz en SW2 | El árbol STP es predecible |
| DHCP centralizado en R3 | Un solo lugar para administrar las direcciones |
| Rutas estáticas con respaldo | Camino principal por R2 y de respaldo por R1 (distancia administrativa 10) |
| WLC + APs | Administración central de las redes inalámbricas |
| Port-security, BPDU Guard, DHCP Snooping | Reduce el riesgo de conexiones no autorizadas y ataques de capa 2 |

## Cómo viaja el tráfico

1. Una PC de **Docentes** pide IP: el broadcast llega a R1/R2, que lo reenvían como unicast a R3 con `ip helper-address`. R3 responde con una IP de `8.37.64.0/21`.
2. Una PC de **Empleados** quiere llegar a un servidor: va a su gateway (SVI de SMC1) y SMC1 enruta entre las VLAN 3 y 2 sin salir del switch multicapa.
3. Una PC de **Docentes** quiere llegar a un servidor: sale por el gateway virtual HSRP, pasa por R2, llega a R3 y R3 la manda a SMC1.
4. Un **cliente WiFi** se asocia a un AP; el AP lo conecta al WLC y el DHCP viene de R3 a través de SMC1.
