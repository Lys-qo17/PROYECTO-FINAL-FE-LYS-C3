# Requerimientos del proyecto

Enunciado del Proyecto Final de Fundamentos de Enrutamiento (ITLA). Antes de empezar, se configura el perfil de usuario de Packet Tracer (menú *Options > User Profile*) con el nombre y la matrícula.

| # | Requerimiento | Dónde se resuelve |
|---|---|---|
| 1 | SSH solo en SMC1 con los usuarios Admin y la matrícula (contraseña cifrada `Cisco123`); banner con nombre y matrícula; en los demás equipos solo hostname y banner | `configs/dispositivos/02-SMC1.txt` y banner en todos |
| 2 | VLAN según las tablas | SMC1, SW1, SW2, SW3, SW4 |
| 3 | Enrutamiento entre VLAN | SVI en SMC1; subinterfaces en R1 y R2 |
| 4 | HSRP en R1 y R2, R2 activo en las VLAN 300, 500 y 999; primera IP utilizable como gateway virtual, segunda y tercera para R1 y R2 | R1 y R2 |
| 5 | SW2 como puente raíz de las VLAN 300, 500 y 999 | SW2 (`root primary`), SW1 (`root secondary`) |
| 6 | Direccionamiento según los cálculos de las tablas | [`03-direccionamiento.md`](03-direccionamiento.md) |
| 7 | PCs y APs reciben IP del servidor DHCP en R3-DHCP | R3-DHCP + `ip helper-address` |
| 8 | LACP entre SW1–SW2 (grupo 1) y entre SMC1–SW3 | `channel-group ... mode active` |
| 9 | Enrutamiento estático estándar para toda la topología | R3, SMC1, R1 y R2 |
| 10 | Ruta estática por defecto hacia el ISP | R3-DHCP |
| 11 | 3 perfiles inalámbricos (Corporativos, Biblioteca, Campus); AP-BIBLIOTECA muestra Corporativos y Biblioteca; AP-LOBBY muestra Campus y Corporativos | WLC: perfiles y grupos de AP |
| 12 | WPA2-Personal con `Cisco123`; acceso al WLC con Admin / `Cisco123` | WLC |
| 13 | Seguridad de switch: control de acceso, port-security, ataques de VLAN, DHCP, ARP y STP | Todos los switches |
| 14 | Máximo 2 direcciones MAC por puerto, violación `shutdown` | Puertos de acceso (excepción en el puerto del WLC) |
| 15 | Conectividad total en la red | [`06-verificacion.md`](06-verificacion.md) |

## Notas de alcance

- El router **ISP** y el **Server-PT Google** no se configuran.
- Los datos que el enunciado no define se asumieron: **VLAN 6** para WIFI, la red **8.37.75.128/27** para la VLAN 999 y las IP de los servidores y del WLC.
- La protección contra ataques de **ARP** (Dynamic ARP Inspection) no se aplicó porque este Packet Tracer no soporta esos comandos. Se compensa con port-security y puertos sin uso apagados.
- DHCP Snooping se aplicó solo en SW4 (switch de la red inalámbrica).
