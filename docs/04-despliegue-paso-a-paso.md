# Despliegue paso a paso

## 1. Preparación

1. Abre el `.pkt` de la topología y configura *Options > User Profile* con el nombre y la matrícula.
2. Ten abiertos los archivos de [`configs/dispositivos/`](../configs/dispositivos/).

## 2. Pegar las configuraciones

Orden: **R3-DHCP → SMC1 → SW3 → SW4 → R1 → R2 → SW1 → SW2**. En cada equipo: abrir la CLI, dar Enter y pegar el archivo. Después de cada uno, revisar que no aparezca `% Invalid input`.

**SMC1 (SSH):** pegar hasta `crypto key generate rsa`, escribir `1024` a mano y Enter, esperar a ver `SMC1(config)#` y pegar el resto.

## 3. Verificar antes de seguir

Comprobar R3, SMC1, HSRP, EtherChannel y STP con los comandos de [`06-verificacion.md`](06-verificacion.md).

## 4. Servidores y PCs

Servidores: *Desktop > IP Configuration > Static*.

| Servidor | IP | Máscara | Gateway | DNS |
|---|---|---|---|---|
| MAIL | 8.37.74.130 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |
| DNS-WEB | 8.37.74.131 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |
| FTP | 8.37.74.132 | 255.255.255.128 | 8.37.74.129 | 8.37.74.131 |

PCs: *Desktop > IP Configuration > DHCP*. Si no toma IP, cambiar a Static y volver a DHCP, y esperar unos 30 segundos.

## 5. WLC, APs y laptops

Se hace por interfaz gráfica. Los puertos de SW4 ya están en la configuración: `Fa0/2` = AP-BIBLIOTECA, `Fa0/3` = AP-LOBBY, `Gig0/2` = WLC.

**Paso 0. IP del WLC** (clic en el WLC > *Config > Management*): IPv4 `8.37.72.10`, máscara `255.255.254.0`, gateway `8.37.72.1`, DNS `8.37.74.131`. Probar `ping 8.37.72.10` desde una PC.

**Paso 1. Asistente inicial** (desde una PC con cable: *Desktop > Web Browser > `http://8.37.72.10`*):
- Crear el usuario `Admin` con contraseña `Cisco123`.
- System Name `WLC-20260837`, Country Dominican Republic, IP `8.37.72.10`, máscara `255.255.254.0`, gateway `8.37.72.1`, VLAN ID `0`.
- Employee Network ON: nombre `Corporativos`, WPA2 Personal, clave `Cisco123`, DHCP Server `8.37.75.97`, Guest OFF.
- Advanced por defecto > Apply > OK, y esperar al reinicio (usar *Fast Forward Time*).

**Paso 2. Entrar:** `https://8.37.72.10` (ahora con la "s") con `Admin` / `Cisco123`.

**Paso 3. Verificar APs:** *MONITOR > Access Point Summary* debe mostrar Total 2 y Up 2.

**Paso 4. Perfiles (WLANs):** *WLANs > Create New > Go*. Crear `Biblioteca` y `Campus` (perfil y SSID iguales). En cada una:
- *General:* Status Enabled, Interface `management`.
- *Security > Layer 2:* WPA+WPA2, WPA2 con AES, **PSK = Enable**, **802.1X = Disable**, clave `Cisco123` (ASCII).
- Verificar que Corporativos también tenga PSK y `Cisco123`.

**Paso 5. Grupos de AP** (*WLANs > Advanced > AP Groups*):
- `Grupo-BIBLIOTECA`: WLANs Corporativos + Biblioteca; AP: AP-BIBLIOTECA.
- `Grupo-LOBBY`: WLANs Campus + Corporativos; AP: AP-LOBBY.
- Un AP no puede estar en los dos grupos. Terminar con *Save Configuration*.

**Paso 6. Laptops:** *Physical* > apagar > quitar el módulo Ethernet > poner el **WPC300N** > encender. *Config > Wireless0*: SSID, **WPA2-PSK**, clave `Cisco123`, DHCP. Solo las laptops cambian de módulo; las PCs mantienen el Ethernet.

## 6. Pruebas y guardado

Pruebas de [`06-verificacion.md`](06-verificacion.md). Guardar cada equipo con `write memory`, el WLC con *Save Configuration* y el archivo `.pkt`.
