# Troubleshooting y lecciones aprendidas

| Problema | Causa | Solución |
|---|---|---|
| `option 43 hex ...` da `% Invalid input` | El formato `hex` no lo acepta esta versión de Packet Tracer | Usar `option 43 ip 8.37.72.10` |
| `crypto key generate rsa` se salta la pregunta al pegar | El pegado envía las líneas siguientes antes de que el equipo pregunte los bits | Pegar hasta ese comando, escribir `1024` a mano y pegar el resto |
| `int range` con comas da error | Falta de espacios entre rangos | Escribir `int range fa0/9 , fa0/17` y `fa0/5 - 6` con espacios |
| El WLC "Server Reset Connection" o "Request Timeout" | Antes del asistente solo responde `http`; después solo `https`; además el reinicio tarda | Usar `http` antes y `https` después, y avanzar con *Fast Forward Time* |
| El WLC aparece en rojo / puerto `err-disabled` en SW4 | `port-security maximum 2` en el puerto del WLC: por ahí pasan las MAC de los clientes inalámbricos | Subir el máximo en ese puerto (se usó 5) y reactivar con `shutdown` / `no shutdown` |
| Laptop con IP `169.254.x.x` (APIPA) | Pidió IP antes de asociarse al AP, o SSID/seguridad incorrectos | Esperar la asociación, pasar a Static y volver a DHCP, y revisar SSID y WPA2-PSK |
| Laptop no conecta con WPA-PSK | Las WLAN usan WPA2 | Elegir **WPA2-PSK** con AES |
| AP no muestra los perfiles correctos | Grupo de AP mal armado | Cada AP en un solo grupo: Biblioteca con Corporativos + Biblioteca; Lobby con Campus + Corporativos |
| Una PC con cable pierde la red tras cambiarle el módulo | Solo las laptops usan el módulo inalámbrico | Devolver el módulo Ethernet y reconectar el cable al puerto de su VLAN |
| La red de otra VLAN no recibe IP por DHCP | `ip helper-address` apuntando al equipo equivocado | En R1 apunta a 8.37.75.101 y en R2 a 8.37.75.105 (la IP de R3 en cada enlace) |
| Port-channel sin tráfico de algunas VLAN | Lista de VLAN permitidas distinta en cada extremo | Usar la misma lista en ambos lados (2-7 entre SMC1 y SW3) |
| Puerto de subida a la raíz se bloquea | `spanning-tree guard root` en el puerto que mira hacia el puente raíz | Root Guard solo en puertos que se alejan de la raíz |

## Cómo reactivar un puerto apagado por port-security

```text
show interfaces status
configure terminal
interface fa0/X
shutdown
no shutdown
end
```

Para ver la causa: `show port-security interface fa0/X`.

## Excepción documentada a la tarea 14

El puerto del WLC en SW4 (`Gig0/2`) tiene `maximum 5` en lugar de 2. Es una decisión consciente: con 2 el puerto se apagaba al conectarse varias laptops, porque las MAC de los clientes inalámbricos aparecen en el puerto del controlador. El resto de puertos de acceso cumple el máximo de 2.
