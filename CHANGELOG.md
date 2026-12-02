# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **translate**: traducir el informe de un programa ya corrido; archivo relativo y explicación (`d2ffacb`)
- **sanitizers**: más errores traducidos, qué hacer sin libasan y taxonomía común (`2c540b3`)
- **pista**: modo pista para evaluaciones, sin la línea ni la corrección (revisión 05 §3) (`f938887`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`af7f352`)

### Corregido

- **sanitizers**: desactivar bwrap al ejecutar binarios ASan/UBSan con nostromo (`81f8170`)
- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`7cddb44`)
- **parser**: rutas de Windows con letra de unidad en los frames (N-ECO-22) (`44e4c73`)
- **sanitizer**: omitir limite de memoria virtual en nostromo y actualizar pin (`defc5b2`)
- **deps**: actualizar pin de nostromo para sandboxing con AppArmor (N-NOSTROMO-01) (`6c0be2c`)

### Documentación

- **readme**: actualizar información de contacto (`5e12cce`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`82ab6f6`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`60c4926`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`9de77c2`)

### Mantenimiento

- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`eb11820`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`1579eac`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`d910205`)
- **deps**: apuntar yutani a INGCOM-UNRN (`16978a6`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`1ae7b57`)
- **ruff**: exigir las reglas B (bugbear, sin B008) (`da2d73a`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`8705875`)
- **deps**: subir yutani a 31f79c9 y las herramientas de las que depende (`5d6049a`)
- **deps**: subir yutani a 4b99a42 y nostromo a 6469841 (N-ECO-14, N-NOSTROMO-01) (`7a4fc38`)
- **deps**: declarar daedalus y nostromo como extras en lugar de importarlos de carpetas hermanas (N-ECO-01) (`26f333b`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`ec98de8`)

### Corregido

- **sanitizers**: no declarar limpio un binario que no fue compilado con sanitizers (N-TETSUO-01) (`af3cf97`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`7beb41f`)
- incorporar manual de uso integral y referencia tecnica (tetsuo) (`c1b1ad0`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`27c8bba`)
