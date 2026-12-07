# Comandos explicados

Cada comando de la configuración, equipo por equipo, con su explicación. Es la base del video explicativo.
Las líneas que empiezan con `!` en los archivos de `configs/` son comentarios y no se listan aquí.

> Convención: `Fa` = FastEthernet, `Gig` = GigabitEthernet. Los comandos repetidos dentro de un mismo equipo se explican la primera vez.

## 1. R3-DHCP

Router central. Conecta R1, R2, SMC1 e ISP, tiene todas las rutas estáticas, la ruta por defecto hacia el ISP y es el servidor DHCP de toda la red.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname R3-DHCP` | Cambia el nombre del equipo a R3-DHCP; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0/0` | Entra a la interfaz de R3 que va hacia R1. |
| `description P2P hacia R1` | Etiqueta informativa: "P2P hacia R1" (documenta a dónde conecta). |
| `ip address 8.37.75.101 255.255.255.252` | Asigna la IP 8.37.75.101 con máscara 255.255.255.252 (/30). IP de R3 en el enlace con R1 (1.ª utilizable de 8.37.75.100/30; R1 usa la .102). |
| `no shutdown` | Enciende la interfaz. |
| `interface GigabitEthernet0/1/0` | Entra a la interfaz de R3 que va hacia R2. |
| `description P2P hacia R2` | Etiqueta informativa: "P2P hacia R2" (documenta a dónde conecta). |
| `ip address 8.37.75.105 255.255.255.252` | Asigna la IP 8.37.75.105 con máscara 255.255.255.252 (/30). IP de R3 en el enlace con R2 (1.ª utilizable de 8.37.75.104/30; R2 usa la .106). |
| `no shutdown` | Igual que antes. |
| `interface GigabitEthernet0/2/0` | Entra a la interfaz de R3 que va hacia SMC1. |
| `description P2P hacia SMC1` | Etiqueta informativa: "P2P hacia SMC1" (documenta a dónde conecta). |
| `ip address 8.37.75.97 255.255.255.252` | Asigna la IP 8.37.75.97 con máscara 255.255.255.252 (/30). IP de R3 en el enlace con SMC1 (1.ª utilizable de 8.37.75.96/30; SMC1 usa la .98). |
| `no shutdown` | Igual que antes. |
| `interface GigabitEthernet0/3/0` | Entra a la interfaz de R3 que va hacia el ISP. |
| `description P2P hacia ISP` | Etiqueta informativa: "P2P hacia ISP" (documenta a dónde conecta). |
| `ip address 209.165.200.225 255.255.255.248` | Asigna la IP 209.165.200.225 con máscara 255.255.255.248 (/29). IP de R3 hacia el ISP (red 209.165.200.224/29; el ISP usa la .226). |
| `no shutdown` | Igual que antes. |
| `ip route 0.0.0.0 0.0.0.0 209.165.200.226` | RUTA POR DEFECTO hacia el ISP (209.165.200.226). 0.0.0.0/0 = cualquier destino desconocido. (Tarea 10.) |
| `ip route 8.37.74.0 255.255.255.128 8.37.75.98` | Red Empleados (VLAN 3): se alcanza por SMC1 (8.37.75.98). |
| `ip route 8.37.74.128 255.255.255.128 8.37.75.98` | Red Servidores (VLAN 2): se alcanza por SMC1 (8.37.75.98). |
| `ip route 8.37.75.0 255.255.255.224 8.37.75.98` | Red Finanzas (VLAN 4): se alcanza por SMC1 (8.37.75.98). |
| `ip route 8.37.75.64 255.255.255.224 8.37.75.98` | Red TI (VLAN 5): se alcanza por SMC1 (8.37.75.98). |
| `ip route 8.37.72.0 255.255.254.0 8.37.75.98` | Red WIFI (VLAN 6): se alcanza por SMC1 (8.37.75.98). |
| `ip route 8.37.64.0 255.255.248.0 8.37.75.106` | Red Docentes (VLAN 300): ruta PRINCIPAL por R2 (8.37.75.106), porque R2 es el router activo de HSRP. |
| `ip route 8.37.75.32 255.255.255.224 8.37.75.106` | Red Académicos (VLAN 500): ruta PRINCIPAL por R2 (8.37.75.106), porque R2 es el router activo de HSRP. |
| `ip route 8.37.75.128 255.255.255.224 8.37.75.106` | Red Admin/Nativa (VLAN 999): ruta PRINCIPAL por R2 (8.37.75.106), porque R2 es el router activo de HSRP. |
| `ip route 8.37.64.0 255.255.248.0 8.37.75.102 10` | Red Docentes (VLAN 300): ruta de RESPALDO por R1 (8.37.75.102). El 10 final es la distancia administrativa; como la normal es 1, solo se usa si cae la ruta por R2 (ruta flotante). |
| `ip route 8.37.75.32 255.255.255.224 8.37.75.102 10` | Red Académicos (VLAN 500): ruta de RESPALDO por R1 (8.37.75.102). El 10 final es la distancia administrativa; como la normal es 1, solo se usa si cae la ruta por R2 (ruta flotante). |
| `ip route 8.37.75.128 255.255.255.224 8.37.75.102 10` | Red Admin/Nativa (VLAN 999): ruta de RESPALDO por R1 (8.37.75.102). El 10 final es la distancia administrativa; como la normal es 1, solo se usa si cae la ruta por R2 (ruta flotante). |
| `ip dhcp excluded-address 8.37.64.1 8.37.64.10` | Excluye 8.37.64.1 a 8.37.64.10 del reparto DHCP. Docentes: protege la IP virtual .1, R1 (.2), R2 (.3) y reserva hasta .10. |
| `ip dhcp excluded-address 8.37.75.33 8.37.75.36` | Excluye 8.37.75.33 a 8.37.75.36 del reparto DHCP. Académicos: protege la virtual .33, R1 (.34), R2 (.35) y reserva hasta .36. |
| `ip dhcp excluded-address 8.37.74.1 8.37.74.10` | Excluye 8.37.74.1 a 8.37.74.10 del reparto DHCP. Empleados: protege el gateway .1 y reserva hasta .10. |
| `ip dhcp excluded-address 8.37.75.1 8.37.75.5` | Excluye 8.37.75.1 a 8.37.75.5 del reparto DHCP. Finanzas: protege el gateway .1 y reserva hasta .5. |
| `ip dhcp excluded-address 8.37.75.65 8.37.75.68` | Excluye 8.37.75.65 a 8.37.75.68 del reparto DHCP. TI: protege el gateway .65 y reserva hasta .68. |
| `ip dhcp excluded-address 8.37.72.1 8.37.72.20` | Excluye 8.37.72.1 a 8.37.72.20 del reparto DHCP. WIFI: protege el gateway .1 y reserva hasta .20 (el WLC usa la .10). |
| `ip dhcp pool DOCENTES` | Crea el pool DHCP DOCENTES y entra a configurarlo. |
| `network 8.37.64.0 255.255.248.0` | Red de la que se reparten direcciones: 8.37.64.0 máscara 255.255.248.0 (/21). |
| `default-router 8.37.64.1` | Gateway que reciben los clientes: 8.37.64.1. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `ip dhcp pool ACADEMICOS` | Crea el pool DHCP ACADEMICOS y entra a configurarlo. |
| `network 8.37.75.32 255.255.255.224` | Red de la que se reparten direcciones: 8.37.75.32 máscara 255.255.255.224 (/27). |
| `default-router 8.37.75.33` | Gateway que reciben los clientes: 8.37.75.33. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `ip dhcp pool EMPLEADOS` | Crea el pool DHCP EMPLEADOS y entra a configurarlo. |
| `network 8.37.74.0 255.255.255.128` | Red de la que se reparten direcciones: 8.37.74.0 máscara 255.255.255.128 (/25). |
| `default-router 8.37.74.1` | Gateway que reciben los clientes: 8.37.74.1. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `ip dhcp pool FINANZAS` | Crea el pool DHCP FINANZAS y entra a configurarlo. |
| `network 8.37.75.0 255.255.255.224` | Red de la que se reparten direcciones: 8.37.75.0 máscara 255.255.255.224 (/27). |
| `default-router 8.37.75.1` | Gateway que reciben los clientes: 8.37.75.1. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `ip dhcp pool TI` | Crea el pool DHCP TI y entra a configurarlo. |
| `network 8.37.75.64 255.255.255.224` | Red de la que se reparten direcciones: 8.37.75.64 máscara 255.255.255.224 (/27). |
| `default-router 8.37.75.65` | Gateway que reciben los clientes: 8.37.75.65. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `ip dhcp pool WIFI` | Crea el pool DHCP WIFI y entra a configurarlo. |
| `network 8.37.72.0 255.255.254.0` | Red de la que se reparten direcciones: 8.37.72.0 máscara 255.255.254.0 (/23). |
| `default-router 8.37.72.1` | Gateway que reciben los clientes: 8.37.72.1. |
| `dns-server 8.37.74.131` | DNS que reciben los clientes: el servidor DNS-WEB (8.37.74.131). |
| `option 43 ip 8.37.72.10` | Option 43: le informa a los APs la IP del WLC (8.37.72.10) para que se registren solos. |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 2. SMC1

Switch multicapa. Único equipo con SSH. Es el gateway (SVI) de las VLAN 2 a 6, enruta entre VLAN, tiene el enlace routed hacia R3, el EtherChannel 2 (LACP) hacia SW3 y el trunk hacia SW4.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname SMC1` | Cambia el nombre del equipo a SMC1; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `service password-encryption` | Cifra las contraseñas que estén en texto claro en la configuración (por ejemplo la de la consola). |
| `ip domain-name itla.local` | Define el dominio del equipo. SSH lo necesita para poder generar las llaves RSA. |
| `username Admin secret Cisco123` | Crea el usuario Admin con contraseña Cisco123 cifrada ('secret'). (Tarea 1.) |
| `username 20260837 secret Cisco123` | Crea el usuario con mi matrícula 20260837, contraseña Cisco123 cifrada. (Tarea 1.) |
| `crypto key generate rsa` | Genera las llaves RSA que usa SSH. Cuando pregunte los bits se escribe 1024 y Enter. Sin esta llave SSH queda deshabilitado. (Sin 'modulus' porque este Packet Tracer no lo acepta.) |
| `ip ssh version 2` | Obliga a usar SSH versión 2, la más segura. |
| `ip ssh time-out 60` | Máximo 60 segundos para completar la autenticación SSH. |
| `ip ssh authentication-retries 3` | Máximo 3 intentos de contraseña antes de cortar la conexión. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `login local` | La consola pide usuario y contraseña de la base de datos local (los usuarios Admin y 20260837). |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `line vty 0 15` | Entra a las 16 líneas virtuales (accesos remotos, como SSH). |
| `login local` | Las líneas virtuales piden usuario y contraseña locales. |
| `transport input ssh` | Permite SOLO SSH en las líneas virtuales; bloquea Telnet porque viaja sin cifrar. |
| `exec-timeout 5 0` | Igual que antes. |
| `vlan 2` | Crea la VLAN 2 y entra a configurarla. |
| `name Servidores` | Le pone el nombre Servidores a la VLAN. |
| `vlan 3` | Crea la VLAN 3 y entra a configurarla. |
| `name Empleados` | Le pone el nombre Empleados a la VLAN. |
| `vlan 4` | Crea la VLAN 4 y entra a configurarla. |
| `name Finanzas` | Le pone el nombre Finanzas a la VLAN. |
| `vlan 5` | Crea la VLAN 5 y entra a configurarla. |
| `name TI` | Le pone el nombre TI a la VLAN. |
| `vlan 6` | Crea la VLAN 6 y entra a configurarla. |
| `name WIFI` | Le pone el nombre WIFI a la VLAN. |
| `vlan 7` | Crea la VLAN 7 y entra a configurarla. |
| `name Nativa` | Le pone el nombre Nativa a la VLAN. |
| `spanning-tree mode rapid-pvst` | Activa Rapid PVST+: spanning-tree rápido (converge en segundos), con una instancia por VLAN. |
| `spanning-tree vlan 2-7 root primary` | Convierte a SMC1 en puente raíz de las VLAN 2-7; baja su prioridad para ganar la elección. |
| `ip routing` | Activa el enrutamiento de capa 3 en el switch multicapa; sin esto no enruta entre VLAN. |
| `interface vlan 2` | Crea/entra a la interfaz virtual (SVI) de la VLAN 2: es el gateway de esa VLAN. |
| `description Gateway Servidores` | Etiqueta informativa: "Gateway Servidores" (documenta a dónde conecta). |
| `ip address 8.37.74.129 255.255.255.128` | Asigna la IP 8.37.74.129 con máscara 255.255.255.128 (/25). Gateway de Servidores: 1.ª utilizable de 8.37.74.128/25. |
| `no shutdown` | Enciende la interfaz. |
| `interface vlan 3` | Crea/entra a la interfaz virtual (SVI) de la VLAN 3: es el gateway de esa VLAN. |
| `description Gateway Empleados` | Etiqueta informativa: "Gateway Empleados" (documenta a dónde conecta). |
| `ip address 8.37.74.1 255.255.255.128` | Asigna la IP 8.37.74.1 con máscara 255.255.255.128 (/25). Gateway de Empleados: 1.ª utilizable de 8.37.74.0/25. |
| `ip helper-address 8.37.75.97` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con SMC1), que es el servidor DHCP. |
| `no shutdown` | Igual que antes. |
| `interface vlan 4` | Crea/entra a la interfaz virtual (SVI) de la VLAN 4: es el gateway de esa VLAN. |
| `description Gateway Finanzas` | Etiqueta informativa: "Gateway Finanzas" (documenta a dónde conecta). |
| `ip address 8.37.75.1 255.255.255.224` | Asigna la IP 8.37.75.1 con máscara 255.255.255.224 (/27). Gateway de Finanzas: 1.ª utilizable de 8.37.75.0/27. |
| `ip helper-address 8.37.75.97` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con SMC1), que es el servidor DHCP. |
| `no shutdown` | Igual que antes. |
| `interface vlan 5` | Crea/entra a la interfaz virtual (SVI) de la VLAN 5: es el gateway de esa VLAN. |
| `description Gateway TI` | Etiqueta informativa: "Gateway TI" (documenta a dónde conecta). |
| `ip address 8.37.75.65 255.255.255.224` | Asigna la IP 8.37.75.65 con máscara 255.255.255.224 (/27). Gateway de TI: 1.ª utilizable de 8.37.75.64/27. |
| `ip helper-address 8.37.75.97` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con SMC1), que es el servidor DHCP. |
| `no shutdown` | Igual que antes. |
| `interface vlan 6` | Crea/entra a la interfaz virtual (SVI) de la VLAN 6: es el gateway de esa VLAN. |
| `description Gateway WIFI` | Etiqueta informativa: "Gateway WIFI" (documenta a dónde conecta). |
| `ip address 8.37.72.1 255.255.254.0` | Asigna la IP 8.37.72.1 con máscara 255.255.254.0 (/23). Gateway de WIFI: 1.ª utilizable de 8.37.72.0/23. |
| `ip helper-address 8.37.75.97` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con SMC1), que es el servidor DHCP. |
| `no shutdown` | Igual que antes. |
| `interface GigabitEthernet1/1/1` | Entra al puerto de SMC1 que va hacia R3. |
| `no switchport` | Convierte el puerto de capa 2 en puerto enrutado (capa 3) para poder ponerle IP. |
| `ip address 8.37.75.98 255.255.255.252` | Asigna la IP 8.37.75.98 con máscara 255.255.255.252 (/30). IP de SMC1 en el enlace con R3 (2.ª utilizable de 8.37.75.96/30). |
| `no shutdown` | Igual que antes. |
| `interface range GigabitEthernet1/0/22 - 23` | Selecciona a la vez los dos puertos físicos que van hacia SW3 (los del EtherChannel 2). |
| `switchport mode trunk` | Pone el puerto en modo troncal (transporta varias VLAN). |
| `switchport nonegotiate` | Apaga DTP: el puerto no negocia trunk automáticamente (seguridad contra ataques de VLAN / switch spoofing). |
| `channel-group 2 mode active` | Mete los puertos en el grupo 2 usando LACP en modo ACTIVE (inicia la negociación). Une los cables en un solo enlace lógico. (Tarea 8.) |
| `interface Port-channel 2` | Entra al enlace lógico (Port-channel 2) que se formó con esos dos puertos. |
| `switchport trunk native vlan 7` | La VLAN nativa del trunk pasa de la 1 a la 7 (seguridad: evita VLAN hopping por doble etiquetado). |
| `switchport trunk allowed vlan 2-7` | El trunk solo deja pasar las VLAN 2-7. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `spanning-tree guard root` | Root Guard: impide que un switch conectado por este puerto se convierta en raíz (seguridad STP). |
| `no shutdown` | Igual que antes. |
| `interface GigabitEthernet1/0/24` | Entra al puerto de SMC1 que va hacia SW4 (APs y WLC). |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport trunk native vlan 7` | Igual que antes. |
| `switchport trunk allowed vlan 6-7` | El trunk solo deja pasar las VLAN 6-7. |
| `spanning-tree guard root` | Igual que antes. |
| `no shutdown` | Igual que antes. |
| `interface range GigabitEthernet1/0/1 - 21` | Selecciona los puertos Gi1/0/1 a Gi1/0/21, que no se usan. |
| `switchport mode access` | Puerto de acceso: para un solo dispositivo final. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Apaga el puerto (buena práctica en puertos sin uso). |
| `interface range GigabitEthernet1/1/2 - 4` | Selecciona los puertos Gi1/1/2 a Gi1/1/4, que no se usan. |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Igual que antes. |
| `end` | Sale directo al modo privilegiado. |
| `configure terminal` | Vuelve a entrar al modo de configuración global (porque el 'end' anterior nos sacó). |
| `ip route 0.0.0.0 0.0.0.0 8.37.75.97` | RUTA POR DEFECTO: todo lo desconocido se envía a R3 (8.37.75.97). |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 3. SW3

Switch de servidores y PCs de las VLAN 2 a 6. Se une a SMC1 con el EtherChannel 2 (LACP).

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname SW3` | Cambia el nombre del equipo a SW3; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `vlan 2` | Crea la VLAN 2 y entra a configurarla. |
| `name Servidores` | Le pone el nombre Servidores a la VLAN. |
| `vlan 3` | Crea la VLAN 3 y entra a configurarla. |
| `name Empleados` | Le pone el nombre Empleados a la VLAN. |
| `vlan 4` | Crea la VLAN 4 y entra a configurarla. |
| `name Finanzas` | Le pone el nombre Finanzas a la VLAN. |
| `vlan 5` | Crea la VLAN 5 y entra a configurarla. |
| `name TI` | Le pone el nombre TI a la VLAN. |
| `vlan 6` | Crea la VLAN 6 y entra a configurarla. |
| `name WIFI` | Le pone el nombre WIFI a la VLAN. |
| `vlan 7` | Crea la VLAN 7 y entra a configurarla. |
| `name Nativa` | Le pone el nombre Nativa a la VLAN. |
| `spanning-tree mode rapid-pvst` | Activa Rapid PVST+: spanning-tree rápido (converge en segundos), con una instancia por VLAN. |
| `spanning-tree portfast bpduguard default` | Activa por defecto BPDU Guard en los puertos PortFast: si llega una BPDU (alguien conectó un switch) el puerto se apaga. Protección contra ataques STP. |
| `interface range GigabitEthernet0/1 - 2` | Selecciona los dos puertos que van hacia SMC1 (EtherChannel 2). |
| `switchport mode trunk` | Pone el puerto en modo troncal (transporta varias VLAN). |
| `switchport nonegotiate` | Apaga DTP: el puerto no negocia trunk automáticamente (seguridad contra ataques de VLAN / switch spoofing). |
| `channel-group 2 mode active` | Mete los puertos en el grupo 2 usando LACP en modo ACTIVE (inicia la negociación). Une los cables en un solo enlace lógico. (Tarea 8.) |
| `interface Port-channel 2` | Entra al enlace lógico Port-channel 2. |
| `switchport trunk native vlan 7` | La VLAN nativa del trunk pasa de la 1 a la 7 (seguridad: evita VLAN hopping por doble etiquetado). |
| `switchport trunk allowed vlan 2-7` | El trunk solo deja pasar las VLAN 2-7. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `no shutdown` | Enciende la interfaz. |
| `interface range FastEthernet0/1 - 3` | Selecciona Fa0/1 a Fa0/3: puertos de los Servidores (VLAN 2). |
| `description VLAN2` | Etiqueta informativa: "VLAN2" (documenta a dónde conecta). |
| `switchport mode access` | Puerto de acceso: para un solo dispositivo final. |
| `switchport access vlan 2` | Asigna el puerto a la VLAN 2, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Activa la seguridad de puertos. (Tareas 13 y 14.) |
| `switchport port-security maximum 2` | Máximo 2 direcciones MAC por puerto (tarea 14). |
| `switchport port-security violation shutdown` | Si aparece una 3.ª MAC, el puerto se apaga (err-disabled) (tarea 14). |
| `switchport port-security mac-address sticky` | Aprende las MAC conectadas y las guarda en la configuración. |
| `spanning-tree portfast` | El puerto pasa a reenvío de inmediato, sin esperar a STP (para PCs, servidores y APs). |
| `spanning-tree bpduguard enable` | Si este puerto de acceso recibe una BPDU, se apaga. |
| `interface range FastEthernet0/4 - 8` | Selecciona Fa0/4 a Fa0/8: puertos de Empleados (VLAN 3). |
| `description VLAN3` | Etiqueta informativa: "VLAN3" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 3` | Asigna el puerto a la VLAN 3, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `interface range FastEthernet0/9 - 11` | Selecciona Fa0/9 a Fa0/11: puertos de Finanzas (VLAN 4). |
| `description VLAN4` | Etiqueta informativa: "VLAN4" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 4` | Asigna el puerto a la VLAN 4, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `interface range FastEthernet0/12 - 13` | Selecciona Fa0/12 y Fa0/13: puertos de TI (VLAN 5). |
| `description VLAN5` | Etiqueta informativa: "VLAN5" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 5` | Asigna el puerto a la VLAN 5, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `interface range FastEthernet0/14 - 18` | Selecciona Fa0/14 a Fa0/18: puertos de WIFI (VLAN 6). |
| `description VLAN6` | Etiqueta informativa: "VLAN6" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 6` | Asigna el puerto a la VLAN 6, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `interface range FastEthernet0/19 - 24` | Selecciona Fa0/19 a Fa0/24, que no se usan. |
| `description VLAN7` | Etiqueta informativa: "VLAN7" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Apaga el puerto (buena práctica en puertos sin uso). |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 4. SW4

Switch de la red inalámbrica (VLAN 6). Fa0/2 = AP-BIBLIOTECA, Fa0/3 = AP-LOBBY, Gig0/2 = WLC. Único con DHCP Snooping.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname SW4` | Cambia el nombre del equipo a SW4; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `vlan 6` | Crea la VLAN 6 y entra a configurarla. |
| `name WIFI` | Le pone el nombre WIFI a la VLAN. |
| `vlan 7` | Crea la VLAN 7 y entra a configurarla. |
| `name Native` | Le pone el nombre Native a la VLAN. |
| `spanning-tree mode rapid-pvst` | Activa Rapid PVST+: spanning-tree rápido (converge en segundos), con una instancia por VLAN. |
| `spanning-tree portfast bpduguard default` | Activa por defecto BPDU Guard en los puertos PortFast: si llega una BPDU (alguien conectó un switch) el puerto se apaga. Protección contra ataques STP. |
| `ip dhcp snooping` | Activa DHCP Snooping: el switch vigila el tráfico DHCP (protección contra servidores DHCP falsos). |
| `ip dhcp snooping vlan 6` | Aplica DHCP Snooping a la VLAN 6 (WIFI). |
| `no ip dhcp snooping information option` | No inserta la 'opción 82' en los paquetes DHCP; si se insertara, R3 los descartaría y no habría IP. |
| `interface GigabitEthernet0/1` | Entra al puerto de SW4 que va hacia SMC1. |
| `switchport mode trunk` | Pone el puerto en modo troncal (transporta varias VLAN). |
| `switchport nonegotiate` | Apaga DTP: el puerto no negocia trunk automáticamente (seguridad contra ataques de VLAN / switch spoofing). |
| `switchport trunk native vlan 7` | La VLAN nativa del trunk pasa de la 1 a la 7 (seguridad: evita VLAN hopping por doble etiquetado). |
| `switchport trunk allowed vlan 6-7` | El trunk solo deja pasar las VLAN 6-7. |
| `ip dhcp snooping trust` | Marca el puerto como CONFIABLE: por aquí sí pueden pasar respuestas DHCP legítimas. |
| `no shutdown` | Enciende la interfaz. |
| `interface FastEthernet0/2` | Entra al puerto Fa0/2, donde está AP-BIBLIOTECA. |
| `description AP-BIBLIOTECA` | Etiqueta informativa: "AP-BIBLIOTECA" (documenta a dónde conecta). |
| `switchport mode access` | Puerto de acceso: para un solo dispositivo final. |
| `switchport access vlan 6` | Asigna el puerto a la VLAN 6, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Activa la seguridad de puertos. (Tareas 13 y 14.) |
| `switchport port-security maximum 2` | Máximo 2 direcciones MAC por puerto (tarea 14). |
| `switchport port-security violation shutdown` | Si aparece una 3.ª MAC, el puerto se apaga (err-disabled) (tarea 14). |
| `switchport port-security mac-address sticky` | Aprende las MAC conectadas y las guarda en la configuración. |
| `spanning-tree portfast` | El puerto pasa a reenvío de inmediato, sin esperar a STP (para PCs, servidores y APs). |
| `spanning-tree bpduguard enable` | Si este puerto de acceso recibe una BPDU, se apaga. |
| `ip dhcp snooping limit rate 15` | Máximo 15 paquetes DHCP por segundo; si se pasa, el puerto se apaga (contra ataques de agotamiento DHCP). |
| `interface GigabitEthernet0/2` | Entra al puerto Gig0/2, donde está el WLC. |
| `description WLC` | Etiqueta informativa: "WLC" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 6` | Asigna el puerto a la VLAN 6, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 5` | Máximo 5 direcciones MAC en este puerto. Excepción a la tarea 14 (el resto de puertos usa 2): por el puerto del WLC pasan las MAC de los clientes inalámbricos y con 2 el puerto se apagaba. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `ip dhcp snooping trust` | Marca el puerto del WLC como confiable para DHCP. |
| `interface FastEthernet0/3` | Entra al puerto Fa0/3, donde está AP-LOBBY. |
| `description AP-LOBBY` | Etiqueta informativa: "AP-LOBBY" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 6` | Asigna el puerto a la VLAN 6, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `ip dhcp snooping limit rate 15` | Máximo 15 paquetes DHCP por segundo; si se pasa, el puerto se apaga (contra ataques de agotamiento DHCP). |
| `interface range FastEthernet0/1 , FastEthernet0/4 - 24` | Selecciona Fa0/1 y Fa0/4 a Fa0/24, que no se usan. |
| `description Native` | Etiqueta informativa: "Native" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Apaga el puerto (buena práctica en puertos sin uso). |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 5. R1

Router de la zona Docentes/Académicos (router-on-a-stick hacia SW1). HSRP en Standby (prioridad 100).

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname R1` | Cambia el nombre del equipo a R1; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0/0` | Entra a la interfaz de R1 que va hacia R3. |
| `description P2P hacia R3-DHCP` | Etiqueta informativa: "P2P hacia R3-DHCP" (documenta a dónde conecta). |
| `ip address 8.37.75.102 255.255.255.252` | Asigna la IP 8.37.75.102 con máscara 255.255.255.252 (/30). IP de R1 en el enlace con R3 (2.ª utilizable de 8.37.75.100/30). |
| `no shutdown` | Enciende la interfaz. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0` | Entra a la interfaz física de R1 que va hacia SW1 (por aquí pasan todas las VLAN). |
| `no ip address` | La interfaz física NO lleva IP: las IPs van en las subinterfaces. |
| `no shutdown` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0.300` | Crea/entra a la subinterfaz 300 de R1 (una subinterfaz por VLAN). |
| `description Docentes` | Etiqueta informativa: "Docentes" (documenta a dónde conecta). |
| `encapsulation dot1Q 300` | La subinterfaz atiende las tramas etiquetadas con la VLAN 300 (802.1Q). Sin esto no funciona. |
| `ip address 8.37.64.2 255.255.248.0` | Asigna la IP 8.37.64.2 con máscara 255.255.248.0 (/21). IP real de R1 en VLAN 300 (2.ª utilizable de 8.37.64.0/21). |
| `ip helper-address 8.37.75.101` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con R1), que es el servidor DHCP. |
| `standby version 2` | Usa HSRP versión 2. |
| `standby 300 ip 8.37.64.1` | Grupo HSRP 300 con IP virtual 8.37.64.1 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 300 priority 100` | Prioridad 100 (la normal). R1 queda en Standby porque R2 tiene 110. |
| `standby 300 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0.500` | Crea/entra a la subinterfaz 500 de R1. |
| `description Academicos` | Etiqueta informativa: "Academicos" (documenta a dónde conecta). |
| `encapsulation dot1Q 500` | La subinterfaz atiende las tramas etiquetadas con la VLAN 500 (802.1Q). Sin esto no funciona. |
| `ip address 8.37.75.34 255.255.255.224` | Asigna la IP 8.37.75.34 con máscara 255.255.255.224 (/27). IP real de R1 en VLAN 500 (2.ª utilizable de 8.37.75.32/27). |
| `ip helper-address 8.37.75.101` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con R1), que es el servidor DHCP. |
| `standby version 2` | Igual que antes. |
| `standby 500 ip 8.37.75.33` | Grupo HSRP 500 con IP virtual 8.37.75.33 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 500 priority 100` | Prioridad 100 (la normal). R1 queda en Standby porque R2 tiene 110. |
| `standby 500 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/0.999` | Crea/entra a la subinterfaz 999 de R1 (VLAN nativa). |
| `description Admin-Nativa` | Etiqueta informativa: "Admin-Nativa" (documenta a dónde conecta). |
| `encapsulation dot1Q 999 native` | La subinterfaz atiende la VLAN 999 SIN etiqueta ('native'), que es la VLAN nativa del trunk. Debe coincidir con 'native vlan 999' en el switch. |
| `ip address 8.37.75.130 255.255.255.224` | Asigna la IP 8.37.75.130 con máscara 255.255.255.224 (/27). IP real de R1 en VLAN 999 (2.ª utilizable de 8.37.75.128/27). |
| `standby version 2` | Igual que antes. |
| `standby 999 ip 8.37.75.129` | Grupo HSRP 999 con IP virtual 8.37.75.129 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 999 priority 100` | Prioridad 100 (la normal). R1 queda en Standby porque R2 tiene 110. |
| `standby 999 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `ip route 0.0.0.0 0.0.0.0 8.37.75.101` | RUTA POR DEFECTO: todo lo desconocido se envía a R3 (8.37.75.101). |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 6. R2

Router ACTIVO de HSRP (prioridad 110) para las VLAN 300, 500 y 999. Router-on-a-stick hacia SW2.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname R2` | Cambia el nombre del equipo a R2; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1/0` | Entra a la interfaz de R2 que va hacia R3. |
| `description P2P hacia R3-DHCP` | Etiqueta informativa: "P2P hacia R3-DHCP" (documenta a dónde conecta). |
| `ip address 8.37.75.106 255.255.255.252` | Asigna la IP 8.37.75.106 con máscara 255.255.255.252 (/30). IP de R2 en el enlace con R3 (2.ª utilizable de 8.37.75.104/30). |
| `no shutdown` | Enciende la interfaz. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1` | Entra a la interfaz física de R2 que va hacia SW2. |
| `no ip address` | La interfaz física NO lleva IP: las IPs van en las subinterfaces. |
| `no shutdown` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1.300` | Crea/entra a la subinterfaz 300 de R2. |
| `description Docentes` | Etiqueta informativa: "Docentes" (documenta a dónde conecta). |
| `encapsulation dot1Q 300` | La subinterfaz atiende las tramas etiquetadas con la VLAN 300 (802.1Q). Sin esto no funciona. |
| `ip address 8.37.64.3 255.255.248.0` | Asigna la IP 8.37.64.3 con máscara 255.255.248.0 (/21). IP real de R2 en VLAN 300 (3.ª utilizable de 8.37.64.0/21). |
| `ip helper-address 8.37.75.105` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con R2), que es el servidor DHCP. |
| `standby version 2` | Usa HSRP versión 2. |
| `standby 300 ip 8.37.64.1` | Grupo HSRP 300 con IP virtual 8.37.64.1 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 300 priority 110` | Prioridad 110, mayor que los 100 de R1: R2 gana y es el ROUTER ACTIVO de este grupo (tarea 4). |
| `standby 300 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1.500` | Crea/entra a la subinterfaz 500 de R2. |
| `description Academicos` | Etiqueta informativa: "Academicos" (documenta a dónde conecta). |
| `encapsulation dot1Q 500` | La subinterfaz atiende las tramas etiquetadas con la VLAN 500 (802.1Q). Sin esto no funciona. |
| `ip address 8.37.75.35 255.255.255.224` | Asigna la IP 8.37.75.35 con máscara 255.255.255.224 (/27). IP real de R2 en VLAN 500 (3.ª utilizable de 8.37.75.32/27). |
| `ip helper-address 8.37.75.105` | Reenvía los broadcast DHCP de los clientes como unicast hacia R3 (su IP en el enlace con R2), que es el servidor DHCP. |
| `standby version 2` | Igual que antes. |
| `standby 500 ip 8.37.75.33` | Grupo HSRP 500 con IP virtual 8.37.75.33 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 500 priority 110` | Prioridad 110, mayor que los 100 de R1: R2 gana y es el ROUTER ACTIVO de este grupo (tarea 4). |
| `standby 500 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1.999` | Crea/entra a la subinterfaz 999 de R2 (VLAN nativa). |
| `description Admin-Nativa` | Etiqueta informativa: "Admin-Nativa" (documenta a dónde conecta). |
| `encapsulation dot1Q 999 native` | La subinterfaz atiende la VLAN 999 SIN etiqueta ('native'), que es la VLAN nativa del trunk. Debe coincidir con 'native vlan 999' en el switch. |
| `ip address 8.37.75.131 255.255.255.224` | Asigna la IP 8.37.75.131 con máscara 255.255.255.224 (/27). IP real de R2 en VLAN 999 (3.ª utilizable de 8.37.75.128/27). |
| `standby version 2` | Igual que antes. |
| `standby 999 ip 8.37.75.129` | Grupo HSRP 999 con IP virtual 8.37.75.129 (1.ª utilizable): es el gateway que usan las PCs; si falla el activo, el otro toma esa IP. (Tarea 4.) |
| `standby 999 priority 110` | Prioridad 110, mayor que los 100 de R1: R2 gana y es el ROUTER ACTIVO de este grupo (tarea 4). |
| `standby 999 preempt` | Preempt: si el router con mayor prioridad se cae y vuelve, recupera el rol de activo. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `ip route 0.0.0.0 0.0.0.0 8.37.75.105` | RUTA POR DEFECTO: todo lo desconocido se envía a R3 (8.37.75.105). |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 7. SW1

Switch de la zona izquierda conectado a R1. Raíz de respaldo (secondary) de STP. EtherChannel 1 (LACP) con SW2.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname SW1` | Cambia el nombre del equipo a SW1; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `vlan 300` | Crea la VLAN 300 y entra a configurarla. |
| `name Docentes` | Le pone el nombre Docentes a la VLAN. |
| `vlan 500` | Crea la VLAN 500 y entra a configurarla. |
| `name Academicos` | Le pone el nombre Academicos a la VLAN. |
| `vlan 999` | Crea la VLAN 999 y entra a configurarla. |
| `name Admin-Nativa` | Le pone el nombre Admin-Nativa a la VLAN. |
| `vlan 7` | Crea la VLAN 7 y entra a configurarla. |
| `name Nativa` | Le pone el nombre Nativa a la VLAN. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `spanning-tree mode rapid-pvst` | Activa Rapid PVST+: spanning-tree rápido (converge en segundos), con una instancia por VLAN. |
| `spanning-tree vlan 300,500,999 root secondary` | SW1 queda como raíz de RESPALDO (secondary): solo toma el rol si SW2 falla. |
| `spanning-tree portfast bpduguard default` | Activa por defecto BPDU Guard en los puertos PortFast: si llega una BPDU (alguien conectó un switch) el puerto se apaga. Protección contra ataques STP. |
| `interface range FastEthernet0/23 - 24` | Selecciona los dos puertos que van hacia el otro switch (EtherChannel 1). |
| `description EtherChannel 1 hacia sw2` | Etiqueta informativa: "EtherChannel 1 hacia sw2" (documenta a dónde conecta). |
| `switchport mode trunk` | Pone el puerto en modo troncal (transporta varias VLAN). |
| `switchport nonegotiate` | Apaga DTP: el puerto no negocia trunk automáticamente (seguridad contra ataques de VLAN / switch spoofing). |
| `channel-group 1 mode active` | Mete los puertos en el grupo 1 usando LACP en modo ACTIVE (inicia la negociación). Une los cables en un solo enlace lógico. (Tarea 8.) |
| `no shutdown` | Enciende la interfaz. |
| `interface Port-channel 1` | Entra al enlace lógico Port-channel 1. |
| `switchport trunk native vlan 999` | La VLAN nativa del trunk pasa de la 1 a la 999 (seguridad: evita VLAN hopping por doble etiquetado). |
| `switchport trunk allowed vlan 300,500,999` | El trunk solo deja pasar las VLAN 300,500,999. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1` | Entra al puerto que va hacia el router R1 (Gig0/0). |
| `description trunk hacia R1 gig0/0` | Etiqueta informativa: "trunk hacia R1 gig0/0" (documenta a dónde conecta). |
| `switchport trunk native vlan 999` | Igual que antes. |
| `switchport trunk allowed vlan 300,500,999` | Igual que antes. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `no shutdown` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/9 , FastEthernet0/17` | Selecciona Fa0/9 y Fa0/17: puertos de Académicos (VLAN 500). |
| `description Academicos` | Etiqueta informativa: "Academicos" (documenta a dónde conecta). |
| `switchport mode access` | Puerto de acceso: para un solo dispositivo final. |
| `switchport access vlan 500` | Asigna el puerto a la VLAN 500, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Activa la seguridad de puertos. (Tareas 13 y 14.) |
| `switchport port-security maximum 2` | Máximo 2 direcciones MAC por puerto (tarea 14). |
| `switchport port-security violation shutdown` | Si aparece una 3.ª MAC, el puerto se apaga (err-disabled) (tarea 14). |
| `switchport port-security mac-address sticky` | Aprende las MAC conectadas y las guarda en la configuración. |
| `spanning-tree portfast` | El puerto pasa a reenvío de inmediato, sin esperar a STP (para PCs, servidores y APs). |
| `spanning-tree bpduguard enable` | Si este puerto de acceso recibe una BPDU, se apaga. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/5 - 6 , FastEthernet0/20` | Selecciona Fa0/5, Fa0/6 y Fa0/20: puertos de Docentes (VLAN 300). |
| `description Docentes` | Etiqueta informativa: "Docentes" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 300` | Asigna el puerto a la VLAN 300, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/1 - 4 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22 , GigabitEthernet0/2` | Selecciona todos los puertos que no se usan. |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Apaga el puerto (buena práctica en puertos sin uso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |

## 8. SW2

Switch conectado a R2. PUENTE RAÍZ (root primary) de las VLAN 300, 500 y 999. EtherChannel 1 (LACP) con SW1.

| Comando | Qué hace |
|---|---|
| `enable` | Entra al modo privilegiado (EXEC), donde se puede ver y configurar todo. |
| `configure terminal` | Entra al modo de configuración global; desde aquí los comandos cambian la configuración. |
| `hostname SW2` | Cambia el nombre del equipo a SW2; así el prompt lo identifica. (Tarea 1: hostname en todos los equipos.) |
| `no ip domain-lookup` | Apaga la búsqueda DNS de comandos mal escritos, para que el error salga al instante y no se quede esperando. |
| `banner motd #Acceso restringido por Lys Yanisell Quezada Oviedo-20260837#` | Mensaje de advertencia al entrar al equipo (MOTD). El # abre y cierra el texto. Lleva mi nombre y matrícula (tarea 1). |
| `enable secret Cisco123` | Contraseña Cisco123 para entrar al modo privilegiado. Se guarda cifrada (hash), más segura que 'enable password'. |
| `line console 0` | Entra a la configuración de la consola (el cable de consola). |
| `password Cisco123` | Contraseña de la consola: Cisco123. |
| `login` | Obliga a pedir la contraseña al conectarse por consola. |
| `logging synchronous` | Evita que los mensajes del sistema interrumpan lo que se está escribiendo. |
| `exec-timeout 5 0` | Cierra la sesión tras 5 minutos y 0 segundos sin actividad (control de acceso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `vlan 300` | Crea la VLAN 300 y entra a configurarla. |
| `name Docentes` | Le pone el nombre Docentes a la VLAN. |
| `vlan 500` | Crea la VLAN 500 y entra a configurarla. |
| `name Academicos` | Le pone el nombre Academicos a la VLAN. |
| `vlan 999` | Crea la VLAN 999 y entra a configurarla. |
| `name Admin-Nativa` | Le pone el nombre Admin-Nativa a la VLAN. |
| `vlan 7` | Crea la VLAN 7 y entra a configurarla. |
| `name Nativa` | Le pone el nombre Nativa a la VLAN. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `spanning-tree mode rapid-pvst` | Activa Rapid PVST+: spanning-tree rápido (converge en segundos), con una instancia por VLAN. |
| `spanning-tree vlan 300,500,999 root primary` | Convierte a SW2 en PUENTE RAÍZ de las VLAN 300, 500 y 999 (tarea 5). Baja su prioridad para ganar la elección. |
| `spanning-tree portfast bpduguard default` | Activa por defecto BPDU Guard en los puertos PortFast: si llega una BPDU (alguien conectó un switch) el puerto se apaga. Protección contra ataques STP. |
| `interface range FastEthernet0/23 - 24` | Selecciona los dos puertos que van hacia el otro switch (EtherChannel 1). |
| `description EtherChannel 1 hacia sw1` | Etiqueta informativa: "EtherChannel 1 hacia sw1" (documenta a dónde conecta). |
| `switchport mode trunk` | Pone el puerto en modo troncal (transporta varias VLAN). |
| `switchport nonegotiate` | Apaga DTP: el puerto no negocia trunk automáticamente (seguridad contra ataques de VLAN / switch spoofing). |
| `channel-group 1 mode active` | Mete los puertos en el grupo 1 usando LACP en modo ACTIVE (inicia la negociación). Une los cables en un solo enlace lógico. (Tarea 8.) |
| `no shutdown` | Enciende la interfaz. |
| `interface Port-channel 1` | Entra al enlace lógico Port-channel 1. |
| `switchport trunk native vlan 999` | La VLAN nativa del trunk pasa de la 1 a la 999 (seguridad: evita VLAN hopping por doble etiquetado). |
| `switchport trunk allowed vlan 300,500,999` | El trunk solo deja pasar las VLAN 300,500,999. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface GigabitEthernet0/1` | Entra al puerto que va hacia el router R2 (Gig0/1). |
| `description trunk hacia R2 gig0/1` | Etiqueta informativa: "trunk hacia R2 gig0/1" (documenta a dónde conecta). |
| `switchport trunk native vlan 999` | Igual que antes. |
| `switchport trunk allowed vlan 300,500,999` | Igual que antes. |
| `switchport mode trunk` | Igual que antes. |
| `switchport nonegotiate` | Igual que antes. |
| `no shutdown` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/5 - 6 , FastEthernet0/20` | Selecciona Fa0/5, Fa0/6 y Fa0/20: puertos de Docentes (VLAN 300). |
| `description Docentes` | Etiqueta informativa: "Docentes" (documenta a dónde conecta). |
| `switchport mode access` | Puerto de acceso: para un solo dispositivo final. |
| `switchport access vlan 300` | Asigna el puerto a la VLAN 300, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Activa la seguridad de puertos. (Tareas 13 y 14.) |
| `switchport port-security maximum 2` | Máximo 2 direcciones MAC por puerto (tarea 14). |
| `switchport port-security violation shutdown` | Si aparece una 3.ª MAC, el puerto se apaga (err-disabled) (tarea 14). |
| `switchport port-security mac-address sticky` | Aprende las MAC conectadas y las guarda en la configuración. |
| `spanning-tree portfast` | El puerto pasa a reenvío de inmediato, sin esperar a STP (para PCs, servidores y APs). |
| `spanning-tree bpduguard enable` | Si este puerto de acceso recibe una BPDU, se apaga. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/9 , FastEthernet0/17` | Selecciona Fa0/9 y Fa0/17: puertos de Académicos (VLAN 500). |
| `description Academicos` | Etiqueta informativa: "Academicos" (documenta a dónde conecta). |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 500` | Asigna el puerto a la VLAN 500, según las tablas. |
| `switchport nonegotiate` | Igual que antes. |
| `switchport port-security` | Igual que antes. |
| `switchport port-security maximum 2` | Igual que antes. |
| `switchport port-security violation shutdown` | Igual que antes. |
| `switchport port-security mac-address sticky` | Igual que antes. |
| `spanning-tree portfast` | Igual que antes. |
| `spanning-tree bpduguard enable` | Igual que antes. |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `interface range FastEthernet0/1 - 4 , FastEthernet0/7 - 8 , FastEthernet0/10 - 16 , FastEthernet0/18 - 19 , FastEthernet0/21 - 22 , GigabitEthernet0/2` | Selecciona todos los puertos que no se usan. |
| `switchport mode access` | Igual que antes. |
| `switchport access vlan 7` | Manda el puerto a la VLAN 7 (sin uso), fuera de las redes reales. |
| `shutdown` | Apaga el puerto (buena práctica en puertos sin uso). |
| `exit` | Sale del submodo actual y vuelve un nivel atrás. |
| `end` | Sale directo al modo privilegiado. |
| `write memory` | Guarda la configuración en la NVRAM; si no, se pierde al reiniciar. |
