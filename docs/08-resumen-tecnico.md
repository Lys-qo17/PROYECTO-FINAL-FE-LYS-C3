# Resumen técnico

## Alcance

Se diseñó y configuró una red de campus en Packet Tracer con 8 equipos de red (3 routers y 5 switches), servidores, PCs, un WLC con 2 APs y 3 laptops. El router ISP y el servidor Google forman parte de la topología pero no se configuran.

## Entregables

- Configuración completa por equipo (`configs/`).
- Documentación del direccionamiento, la topología y cada comando (`docs/`).
- Hoja de cálculo con el direccionamiento calculado por fórmulas (`excel/`).
- Registro de prompts usados con IA (`prompts/`).

## Decisiones técnicas relevantes

1. **VLSM de mayor a menor:** de /21 a /30, sin solapamientos.
2. **Redundancia en dos niveles:** HSRP para el gateway de docentes/académicos y rutas flotantes en R3 (principal por R2, respaldo por R1 con distancia administrativa 10).
3. **Aislamiento de capa 2:** VLAN nativa distinta de la 1, DTP apagado, puertos sin uso en VLAN 7 y apagados.
4. **DHCP centralizado:** un solo servidor en R3 con `ip helper-address` en cada gateway y option 43 para el descubrimiento del WLC.
5. **Excepción en port-security:** el puerto del WLC permite 5 MAC por el comportamiento de los clientes inalámbricos.

## Problemas encontrados y resueltos

- Sintaxis de `option 43` y pegado de `crypto key generate rsa`.
- Errores de transcripción en la configuración (nombres de interfaz, máscaras de pools DHCP, `helper-address` cruzado, VLAN 999 con encapsulación incorrecta, puerto de enlace metido por error en un EtherChannel).
- Apagado del puerto del WLC por port-security.
- Inicio de sesión y reinicio del WLC en Packet Tracer.

## Pendiente

<!-- EDITAR: actualiza esta sección con el estado final -->
- Confirmar la red inalámbrica **Biblioteca** y **Campus** con sus laptops.
- Probar HSRP (failover), SSH, puente raíz y pings entre todas las redes.
