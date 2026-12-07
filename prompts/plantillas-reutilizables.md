# Plantillas de prompts reutilizables

Sustituye lo que está entre `{llaves}`.

## Adaptar una configuración a una matrícula

```text
Adjunto el enunciado y un TXT con las configuraciones. Edita el TXT con mi matrícula {matrícula}
(prefijo X.X = {prefijo}) y mi nombre {nombre completo}. Cambia IP, banners y usuarios.
Mantén el formato. Dime en el chat qué cambiaste.
```

## Calcular un esquema VLSM y explicarlo

```text
Calcula el direccionamiento con VLSM para estas redes: {lista de redes con hosts}.
Ordénalas de mayor a menor. Para cada una muestra: bits de host, prefijo, máscara,
salto, dirección de red, rango utilizable y broadcast. Explica el método para
exponerlo en un video.
```

## Explicar una configuración comando por comando

```text
Toma esta configuración y, para cada equipo, escribe cada comando completo seguido
de una explicación corta que pueda leer en un video. Agrupa por equipo y no resumas
comandos repetidos: ponlos todos.
```

## Revisar un TXT contra el enunciado

```text
Revisa mi TXT contra el enunciado. Encuentra errores de sintaxis, nombres de interfaz,
máscaras y direcciones. Corrige sin cambiar el formato. Dime en el chat qué estaba mal
y por qué, equipo por equipo.
```

## Diagnosticar un problema en Packet Tracer

```text
Tengo este problema: {descripción}. Adjunto {captura o salida de show}.
Dime las causas más probables en orden y una prueba concreta para descartar cada una.
No me des cambios de configuración sin explicar por qué.
```

## Comparar dos configuraciones y fusionar mejoras

```text
Compara mi TXT con este otro. Aplica a mío solo los cambios que mejoren el funcionamiento,
conservando mi formato, IP, nombre y matrícula. Explica cada cambio y también lo que
decidiste no adoptar.
```

## Preparar un repositorio de GitHub

```text
Prepara un repositorio profesional para este proyecto: README con descripción, topología,
direccionamiento, estructura, cómo reproducir y verificación; carpeta docs; configs por
equipo; y un historial de prompts. Deja marcado con <!-- EDITAR --> lo que debo completar.
```
