# Historial de prompts

Orden aproximado en que se usó la IA durante el proyecto.

---

## 1. Adaptar la configuración a mi matrícula

**Objetivo:** partir de una configuración base y personalizarla.

**Prompt:**
> Tengo esta tarea (PDF del enunciado) y este TXT con las configuraciones. Edita el TXT usando mi matrícula (2026-0837) y mi nombre (Lys Yanisell Quezada Oviedo), y envíamelo.

**Resultado:** prefijo `X.X = 8.37` en todas las IP, matrícula y nombre en los banners y en el usuario SSH, y la *option 43* recalculada a hexadecimal.

---

## 2. Guía explicativa para el video

**Objetivo:** tener un guion para explicar el proyecto.

**Prompt:**
> Mándame un TXT explicativo. Primero explica cómo se hicieron los saltos y el direccionamiento para yo explicarlo en el video. Después un párrafo para explicar la topología, y luego cada comando de la configuración paso por paso, como guía para hablar en el video.

**Resultado:** documento con el cálculo por VLSM, un guion de la topología y la explicación de los comandos.

---

## 3. Comandos completos, no resumidos

**Objetivo:** que la guía incluyera todo.

**Prompt:**
> Desarrolla bien ese TXT: hubo configuraciones que no pusiste completas. Pon todos los comandos escritos, que yo no tenga que copiar y pegar de otro lado, y explica cada uno.

**Resultado:** cada línea de la configuración escrita completa y con su explicación (verificada contra el archivo de configuración).

---

## 4. Excel del direccionamiento

**Objetivo:** una hoja de cálculo que explique y calcule las redes.

**Prompt:**
> Hazme un Excel que explique el direccionamiento.

**Prompt de seguimiento:**
> Organízalo mejor y que no se vea tan de IA. En los hosts requeridos, la red con más hosts se resuelve primero (VLSM): ordénalo así.

**Resultado:** libro con fórmulas (hosts, bits, prefijo, máscara, salto, red, rango y broadcast), ordenado de mayor a menor número de hosts, más hojas de HSRP, IP de equipos, rutas y DHCP.

---

## 5. Revisión de mi propio TXT

**Objetivo:** detectar errores sin cambiar el formato.

**Prompt:**
> Te mando mi TXT. Si algo está mal, modifícalo, pero deja el formato como está. Dime en el chat qué tenía mal. Y abajo, en el chat, ponme el paso a paso de lo que toca después de pegar todo: servidores, computadoras, WLC y la parte inalámbrica.

**Resultado:** lista de errores por equipo (interfaces, máscaras de pools DHCP, `helper-address`, encapsulación de la VLAN 999, un puerto metido por error en un EtherChannel, entre otros) y el procedimiento posterior al pegado.

---

## 6. Depuración en Packet Tracer

**Objetivo:** resolver los problemas que aparecieron al probar.

**Prompts (resumidos):**
> Me sale este error al aplicar `option 43 hex ...` (se pegó la salida de la CLI).
>
> Me sale esta pantalla del asistente del WLC y no avanza (captura).
>
> La laptop tomó una dirección APIPA (captura de la configuración).
>
> El WLC sale con "Request Timeout" y el enlace en rojo (captura de la topología).
>
> Este es el `show interfaces status` de SW4 (salida pegada).
>
> Esta es la salida de `show port-security` de SW4 (captura).

**Resultado:** `option 43 ip <IP>` en lugar de `hex`; recomendaciones sobre `http`/`https` y el reinicio del WLC; diagnóstico del puerto `err-disabled` por port-security en el puerto del WLC.

---

## 7. Resumen técnico del trabajo

**Prompt:**
> Hazme un resumen técnico largo, como resumen ejecutivo, de todo lo que hemos hecho: lo que funciona, lo que no y lo que intentamos para solucionarlo.

**Resultado:** base de [`docs/08-resumen-tecnico.md`](../docs/08-resumen-tecnico.md).

---

## 8. Preparación del video

**Prompt:**
> Mándame de nuevo el paso a paso para después de pegar el TXT (servidores, computadoras, WLC, wireless) y ayúdame a conectar dos computadoras en el video. Quiero que todo salga bien para no grabar dos veces.

**Resultado:** ensayo previo, guion por clips, plan de rescate y comprobaciones.

---

## 9. Comparar con otras configuraciones y mejorar la mía

**Prompt:**
> Edita mi TXT con lo que está en el de mi compañera, pero deja mi formato natural, y no cambies mi IP, matrícula ni nombre. Analiza cada cambio para que me funcione; no lo hagas por hacer.

**Resultado:** mejoras puntuales (RSA aparte, puertos sin uso en rangos separados, puerto del WLC en SW4, secciones de servidores y WLC) y la lista de lo que **no** se adoptó, con su motivo.

---

## 10. Ajuste de port-security en el puerto del WLC

**Prompt:**
> Cambia el máximo de MAC del puerto del WLC a 5 y no 10.

**Resultado:** `switchport port-security maximum 5` solo en ese puerto; el resto se mantiene en 2.

---

## 11. Preparar el repositorio

**Prompt:**
> Hazme un ZIP con la estructura, con los prompts, con la configuración y que explique para qué sirve la topología. Es para subirlo a GitHub: que quede profesional y listo para yo solo editarle un par de cosas.

**Resultado:** este repositorio.
