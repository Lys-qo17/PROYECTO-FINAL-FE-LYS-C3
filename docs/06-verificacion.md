# Verificación

## Comandos por equipo

| Equipo | Comando | Resultado esperado |
|---|---|---|
| R3-DHCP | `show ip interface brief` | Gi0/0/0, Gi0/1/0, Gi0/2/0 y Gi0/3/0 en up/up |
| R3-DHCP | `show ip route` | Rutas `S` hacia las redes y `S*` 0.0.0.0/0 vía 209.165.200.226 |
| R3-DHCP | `show ip dhcp pool` | 6 pools: DOCENTES, ACADEMICOS, EMPLEADOS, FINANZAS, TI, WIFI |
| R3-DHCP | `ping 8.37.75.98` / `.102` / `.106` | Responde (SMC1, R1 y R2) |
| SMC1 | `show ip interface brief` | Vlan2 a Vlan6 y Gi1/1/1 en up/up |
| SMC1 | `show etherchannel summary` | Po2 (SU) con Gi1/0/22 y Gi1/0/23 (P) |
| SMC1 | `show ip ssh` | SSH Enabled - version 2.0 |
| R1 / R2 | `show standby brief` | R2 Active y R1 Standby en los grupos 300, 500 y 999 |
| SW1 / SW2 | `show etherchannel summary` | Po1 (SU) con Fa0/23 y Fa0/24 (P) |
| SW2 | `show spanning-tree vlan 300` | "This bridge is the root" |
| SW3 | `show etherchannel summary` | Po2 (SU) |
| SW4 | `show interfaces status` | Fa0/2, Fa0/3, Gig0/1 y Gig0/2 en `connected` |
| SW4 | `show port-security` | Sin violaciones |

## Pruebas desde los clientes

- PCs: `ipconfig` debe mostrar IP del pool de su VLAN y el gateway correcto.
- PC de Empleados: `ping 8.37.74.131` (servidor), `ping 8.37.64.1` (gateway HSRP de Docentes) y `ping 8.37.75.65` (gateway de TI).
- Laptops: IP 8.37.72.x u 8.37.73.x con gateway 8.37.72.1; `ping 8.37.72.1` y `ping 8.37.74.131`.
- SSH desde una PC: `ssh -l Admin 8.37.75.65` y `ssh -l 20260837 8.37.75.65` (contraseña `Cisco123`).
- WLC: *MONITOR > Clients* debe listar las laptops conectadas.

## Nota sobre `8.8.8.8`

El ping a `8.8.8.8` solo responde si el router ISP tiene ruta de regreso hacia la red 8.37.0.0/16. El ISP no se configura en este proyecto, por lo que esa prueba puede no responder.
