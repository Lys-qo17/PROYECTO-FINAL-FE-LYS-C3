# Direccionamiento

## Prefijo base

Los últimos dígitos de la matrícula **2026-0837** son **08.37**. El cero de la izquierda no cuenta, así que **X.X = 8.37**. (La regla de sustituir por 100 solo aplica si los dos primeros dígitos son `00`.)

## Método de cálculo

1. Tomar los hosts requeridos.
2. Buscar el menor `n` tal que `2^n − 2 ≥ hosts` (se restan la dirección de red y la de broadcast).
3. Prefijo = `32 − n`.
4. Convertir el prefijo a máscara decimal.
5. **Salto** (tamaño de bloque) = `256 − octeto de la máscara`, en el octeto donde cae el límite de la máscara.
6. Primera utilizable = red + 1; broadcast = siguiente red − 1.

## Cálculo red por red (de mayor a menor)

| Orden | Red | Hosts | n | Prefijo | Máscara | Salto | Red | Utilizables | Broadcast |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Docentes (300) | 1500 | 11 | /21 | 255.255.248.0 | 8 (3.er octeto) | 8.37.64.0 | 64.1 a 71.254 | 8.37.71.255 |
| 2 | WIFI (6) | 350 | 9 | /23 | 255.255.254.0 | 2 (3.er octeto) | 8.37.72.0 | 72.1 a 73.254 | 8.37.73.255 |
| 3 | Empleados (3) | 100 | 7 | /25 | 255.255.255.128 | 128 | 8.37.74.0 | .1 a .126 | 8.37.74.127 |
| 4 | Servidores (2) | 64 | 7 | /25 | 255.255.255.128 | 128 | 8.37.74.128 | .129 a .254 | 8.37.74.255 |
| 5 | Finanzas (4) | 25 | 5 | /27 | 255.255.255.224 | 32 | 8.37.75.0 | .1 a .30 | 8.37.75.31 |
| 6 | Académicos (500) | 20 | 5 | /27 | 255.255.255.224 | 32 | 8.37.75.32 | .33 a .62 | 8.37.75.63 |
| 7 | Admin/Nativa (999) | n/a (se asumió /27) | 5 | /27 | 255.255.255.224 | 32 | 8.37.75.128 | .129 a .158 | 8.37.75.159 |
| 8 | TI (5) | 16 | 5 | /27 | 255.255.255.224 | 32 | 8.37.75.64 | .65 a .94 | 8.37.75.95 |
| 9 | R3-ISP | 6 | 3 | /29 | 255.255.255.248 | 8 | 209.165.200.224 | .225 a .230 | 209.165.200.231 |
| 10 | P2P R3-SMC1 | 2 | 2 | /30 | 255.255.255.252 | 4 | 8.37.75.96 | .97 y .98 | 8.37.75.99 |
| 11 | P2P R3-R1 | 2 | 2 | /30 | 255.255.255.252 | 4 | 8.37.75.100 | .101 y .102 | 8.37.75.103 |
| 12 | P2P R3-R2 | 2 | 2 | /30 | 255.255.255.252 | 4 | 8.37.75.104 | .105 y .106 | 8.37.75.107 |

Casos que conviene recordar:
- **64 hosts** no caben en un /26 (da 62 utilizables), por eso se sube a /25.
- **16 hosts** no caben en un /28 (da 14), por eso se sube a /27.

## HSRP

Primera utilizable = IP virtual (gateway), segunda = R1, tercera = R2. R2 tiene prioridad 110 (activo) y R1 100 (standby), con `preempt` en ambos.

| VLAN | IP virtual | R1 | R2 |
|---|---|---|---|
| 300 | 8.37.64.1 | 8.37.64.2 | 8.37.64.3 |
| 500 | 8.37.75.33 | 8.37.75.34 | 8.37.75.35 |
| 999 | 8.37.75.129 | 8.37.75.130 | 8.37.75.131 |

## Enlaces punto a punto

| Enlace | Extremo A | Extremo B |
|---|---|---|
| R3 – R1 | R3 Gi0/0/0 = 8.37.75.101 | R1 Gi0/0/0 = 8.37.75.102 |
| R3 – R2 | R3 Gi0/1/0 = 8.37.75.105 | R2 Gi0/1/0 = 8.37.75.106 |
| R3 – SMC1 | R3 Gi0/2/0 = 8.37.75.97 | SMC1 Gi1/1/1 = 8.37.75.98 |
| R3 – ISP | R3 Gi0/3/0 = 209.165.200.225 | ISP = 209.165.200.226 |

## Equipos con IP fija

| Equipo | IP | Máscara | Gateway | DNS |
|---|---|---|---|---|
| MAIL | 8.37.74.130 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |
| DNS-WEB | 8.37.74.131 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |
| FTP | 8.37.74.132 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |
| WLC | 8.37.72.10 | 255.255.254.0 | 8.37.72.1 | 8.37.74.131 |

## DHCP (R3-DHCP)

| Pool | Red | Gateway | Excluidas |
|---|---|---|---|
| DOCENTES | 8.37.64.0/21 | 8.37.64.1 | 8.37.64.1 a .10 |
| ACADEMICOS | 8.37.75.32/27 | 8.37.75.33 | 8.37.75.33 a .36 |
| EMPLEADOS | 8.37.74.0/25 | 8.37.74.1 | 8.37.74.1 a .10 |
| FINANZAS | 8.37.75.0/27 | 8.37.75.1 | 8.37.75.1 a .5 |
| TI | 8.37.75.64/27 | 8.37.75.65 | 8.37.75.65 a .68 |
| WIFI | 8.37.72.0/23 | 8.37.72.1 | 8.37.72.1 a .20 |

Todos entregan como DNS `8.37.74.131` (DNS-WEB). El pool WIFI incluye `option 43 ip 8.37.72.10` para que los APs encuentren el WLC.

## Datos asumidos

El enunciado no define: el número de VLAN de WIFI (se usó **6**), la red de la VLAN 999 (se usó **8.37.75.128/27**) y las IP de los servidores y del WLC. Si el profesor indica otros valores, solo cambian esas líneas.

La hoja de cálculo [`../excel/`](../excel/) recalcula todo con fórmulas: basta con cambiar X.X o los hosts.
