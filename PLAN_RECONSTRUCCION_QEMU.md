# PLAN DE RECONSTRUCCIÓN: qemu-kvm-traduccion
# Fecha: 2026-04-03
# Fuente de datos: 11 transcripts en /mnt/transcripts/

---

## OBJETIVO

Reconstruir en /home/claude/qemu-kvm-traduccion/ la estructura completa del
proyecto tal como existía antes de perderse, extrayendo todo el contenido
recuperable de los transcripts.

---

## FUENTES DISPONIBLES

| Transcript | Contenido principal |
|---|---|
| 2026-03-14-19-52-39 | Estructura inicial, FASE 0 caps 02-09, metodología |
| 2026-03-14-21-57-42 | FASE 1-3 caps 02-06, glosario, errores iniciales |
| 2026-03-15-01-44-48 | FASE 3-5 caps 02-06, validaciones |
| 2026-03-19-21-58-14 | FASE 3 cap08 completa |
| 2026-03-20-01-18-34 | FASE 1-2 cap09 |
| 2026-03-20-07-28-23 | FASE 3 cap10 completa |
| 2026-03-21-00-48-53 | FASE 1 cap11 |
| 2026-03-21-03-11-16 | FASE 3 caps 11-12 |
| 2026-03-21-20-50-05 | FASE 3-5 caps 12-13 |
| 2026-03-27-01-03-25 | version_completa/, ANALISIS_epub_extraido.md, INDICE.md |

---

## ESTRUCTURA DE CARPETAS A CREAR

```
/home/claude/qemu-kvm-traduccion/
│
├── INDICE.md
├── ANALISIS_epub_extraido.md
│
├── epub_original/
│   └── (requiere upload del .epub original — no recuperable de transcripts)
│
├── epub_extraido/
│   ├── META-INF/
│   │   └── container.xml
│   ├── OEBPS/
│   │   ├── Text/
│   │   │   ├── chapter002.xhtml  (cap2 a cap14 — 13 archivos)
│   │   │   └── ...
│   │   └── Images/
│   │       └── (1075 jpg — requieren upload)
│   ├── content.opf
│   ├── toc.ncx
│   ├── stylesheet.css
│   ├── page_styles.css
│   ├── cover.jpeg
│   └── titlepage.xhtml
│
├── capitulos/
│   ├── cap02/  ← COMPLETO en transcripts
│   │   ├── fase0/ chapterXXX.html + xhtml + scripts/
│   │   ├── fase1/ chapterXXX.html + scripts/
│   │   ├── fase2/ FASE2_terminos.md + scripts/
│   │   ├── fase3/ chapter002.html  ← PRIORITARIO
│   │   ├── fase4/ FASE4_validacion.md + scripts/
│   │   └── fase5/ FASE5_resultados.md
│   ├── cap03/  ← COMPLETO
│   ├── cap04/  ← COMPLETO
│   ├── cap05/  ← COMPLETO
│   ├── cap06/  ← COMPLETO
│   ├── cap07/  ← COMPLETO
│   ├── cap08/  ← COMPLETO
│   ├── cap09/  ← COMPLETO
│   ├── cap10/  ← COMPLETO
│   ├── cap11/  ← COMPLETO
│   ├── cap12/  ← COMPLETO
│   └── cap13/  ← COMPLETO
│       (cap14 = apéndice, sin imágenes, texto breve)
│
├── errores/
│   └── ERROR_YYYYMMDD_HHMM.md  (28+ archivos recuperables)
│
├── glosario/
│   ├── GLOSARIO_EN_INGLES.md
│   └── GLOSARIO_TRADUCIDOS.md
│
├── metodologia/
│   ├── FASES_DESCRIPCION.md     ← versión 3.3 completa en transcripts
│   ├── CRITERIO_TERMINOS.md
│   ├── CONVENCION_SCRIPTS.md
│   └── PROCEDIMIENTO_AGREGAR_SECTIONS.md
│
└── version_completa/
    ├── README.md
    ├── cover.jpeg
    ├── capitulos/   (13 HTML — recuperables de transcripts)
    ├── imagenes/    (1075 jpg — requieren upload)
    └── estilos/     stylesheet.css + page_styles.css
```

---

## PRIORIDADES DE RECUPERACIÓN

### PRIORIDAD 1 — Archivos de traducción (el trabajo real)
Los HTML de fase3 son el producto del proyecto. Son los únicos que no se
pueden regenerar sin rehacerlo todo.

| Archivo | Transcript fuente | Estado |
|---|---|---|
| cap02/fase3/chapter002.html | 2026-03-14-21-57-42 / 03-15 | Recuperable |
| cap03/fase3/chapter003.html | 2026-03-14-21-57-42 / 03-15 | Recuperable |
| cap04/fase3/chapter004.html | 2026-03-14-21-57-42 / 03-15 | Recuperable |
| cap05/fase3/chapter005.html | 2026-03-15-01-44-48 | Recuperable |
| cap06/fase3/chapter006.html | 2026-03-15-01-44-48 | Recuperable |
| cap07/fase3/chapter007.html | 2026-03-15-01-44-48 | Recuperable |
| cap08/fase3/chapter008.html | 2026-03-19-21-58-14 | Recuperable |
| cap09/fase3/chapter009.html | 2026-03-20-01-18-34 | Recuperable |
| cap10/fase3/chapter010.html | 2026-03-20-07-28-23 | Recuperable |
| cap11/fase3/chapter011.html | 2026-03-21-03-11-16 | Recuperable |
| cap12/fase3/chapter012.html | 2026-03-21-03-11-16 | Recuperable |
| cap13/fase3/chapter013.html | 2026-03-21-20-50-05 | Recuperable |
| cap14/fase3/chapter014.html | 2026-03-21-20-50-05 | Recuperable |

La fuente más confiable para los HTML finales es version_completa/capitulos/,
cuyo contenido aparece en el transcript 2026-03-27-01-03-25 (después de que se
corrieron todas las fases 4 y 5).

### PRIORIDAD 2 — Metodología y glosario
Archivos de referencia para futuros proyectos de traducción.
- FASES_DESCRIPCION.md v3.3 — completamente recuperable del transcript 03-20
- CRITERIO_TERMINOS.md — recuperable del transcript 03-14
- GLOSARIO_EN_INGLES.md + GLOSARIO_TRADUCIDOS.md — parcialmente recuperables
- ERRORES 28+ archivos — recuperables de los transcripts por capítulo

### PRIORIDAD 3 — Scripts de trabajo
Los scripts Python de traducción, validación y análisis de cada fase.
Son útiles como referencia pero no son el entregable.

### NO RECUPERABLE
- epub_original/ — requiere que el usuario suba el .epub de nuevo
- epub_extraido/OEBPS/Images/ — 1075 jpg, requieren subir el epub
- version_completa/imagenes/ — ídem

---

## PASOS DE EJECUCIÓN

### PASO 1: Crear estructura de carpetas vacía
Crear todos los directorios con un solo script bash.
Duración estimada: 2 minutos.

### PASO 2: Recuperar HTML de fase3 (PRIORITARIO)
Extraer el contenido HTML completo de cada capítulo desde el transcript
correspondiente. La fuente principal será version_completa/capitulos/ tal
como aparece en el transcript 2026-03-27.
- 13 archivos HTML
- Duración estimada: 30-60 minutos (un capítulo a la vez para verificar)

### PASO 3: Recuperar metodología
Extraer los 4 archivos .md de metodologia/ desde los transcripts.
- Duración estimada: 10 minutos

### PASO 4: Recuperar glosario
Extraer GLOSARIO_EN_INGLES.md y GLOSARIO_TRADUCIDOS.md.
- Duración estimada: 10 minutos

### PASO 5: Recuperar errores
Extraer los 28+ archivos ERROR_*.md desde los transcripts.
- Duración estimada: 20 minutos

### PASO 6: Recuperar INDICE.md y otros archivos raíz
Extraer INDICE.md y ANALISIS_epub_extraido.md.
- Duración estimada: 5 minutos

### PASO 7: Recuperar scripts de fases (secundario)
Extraer los scripts Python de cada capítulo/fase.
- Duración estimada: variable, según demanda

### PASO 8: Inicializar git
```bash
git init
git config user.email "proyecto@traduccion.local"
git config user.name "Proyecto Traduccion"
git add -A
git commit -m "Reconstrucción desde transcripts 2026-04-03"
```

### PASO 9 (cuando el usuario suba el epub)
Extraer epub → epub_extraido/ y epub_original/
Copiar imágenes → version_completa/imagenes/
Generar epub final con zipfile

---

## ORDEN DE EJECUCIÓN RECOMENDADO

1. Crear estructura de carpetas (Paso 1)
2. Recuperar version_completa/capitulos/*.html (fuente de Paso 2)
3. Recuperar metodología y glosario (Pasos 3-4)
4. Recuperar errores (Paso 5)
5. Recuperar INDICE.md (Paso 6)
6. Git init + commit base (Paso 8)
7. Recuperar scripts bajo demanda (Paso 7)

---

## NOTA SOBRE FIDELIDAD

Los HTML extraídos de los transcripts pueden tener pequeñas diferencias de
formato (escapes JSON, saltos de línea dobles) que se limpiarán al extraer.
El contenido de texto traducido es fiel al original porque los transcripts
guardan la salida exacta de los comandos ejecutados.
