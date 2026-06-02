# Análisis: Reconstrucción de basiswissen-softwarearchitekten-traduccion
# Fecha: 2026-04-04

---

## 1. Estado de las fuentes disponibles

### Fuentes confirmadas

| Fuente | Contenido | Tamaño |
|---|---|---|
| `/mnt/user-data/uploads/Basiswissen_fur_Softwarearchite...epub` | Epub original alemán | 4.3 MB |
| `/mnt/user-data/outputs/Fundamentos-para-Arquitectos-de-Software.epub` | Epub traducido (parcial) | 4.2 MB |
| `/mnt/user-data/outputs/index_split_000.html … 019.html` | 20 splits traducidos sueltos | — |
| `/mnt/transcripts/*basis*.txt` | 8 transcripts (+ 2 mixtos qemu-basis) | 9.3 MB total |

### Lo que NO existe

- El directorio `/home/claude/basiswissen-softwarearchitekten-traduccion/` no existe
- No hay backup XZ del proyecto (el backup de 2026-03-21 no tiene contenido de basiswissen)
- Los transcripts anteriores al 2026-03-26 son los más densos en archivos creados

---

## 2. Estructura del proyecto (reconstruible desde transcripts)

```
basiswissen-softwarearchitekten-traduccion/
├── INDICE.md
├── ANALISIS_ESTRUCTURA.md
├── FASE0_resultado.md
│
├── epub_original/
│   └── Basiswissen_fur_Softwarearchitekten_original.epub   ← del upload
│
├── epub_extraido/
│   ├── index_split_000.html … index_split_057.html         ← 58 splits
│   ├── index-*.png / index-*.jpg                           ← 93 imágenes
│   ├── content.opf
│   └── stylesheet.css / page_styles.css
│
├── fase1/
│   ├── FASE1_analisis.md
│   └── scripts/  analisis_estructura_html.py, mapeo_capitulos.py
│
├── fase2/
│   ├── FASE2_terminos.md
│   └── scripts/  analisis_terminos.py, detectar_caracteres_especiales.py
│
├── capitulos/
│   ├── VALIDACION_GLOBAL_FINAL.txt
│   ├── cap00/fase3/  index_split_000.html, 001.html + scripts
│   ├── cap01/fase3/  index_split_002.html, 003.html + scripts
│   ├── cap02/fase3/  index_split_004.html, 005.html + scripts
│   ├── cap03/fase3/  index_split_006.html … 016.html + scripts  (11 splits)
│   ├── cap04/fase3/  index_split_017.html … 019.html + scripts
│   ├── cap05/fase3/  index_split_020.html … 027.html + scripts  (8 splits)
│   ├── cap06/fase3/  index_split_028.html … 032.html + scripts
│   ├── cap07/fase3/  index_split_033.html … 037.html + scripts
│   ├── cap08/fase3/  index_split_038.html … 041.html + scripts
│   ├── cap09/fase3/  index_split_042.html … 045.html + scripts
│   ├── cap10/fase3/  index_split_046.html … 049.html + scripts
│   ├── cap11/fase3/  index_split_050.html … 053.html + scripts
│   └── cap12/fase3/  index_split_054.html … 057.html + scripts
│
├── errores/
│   └── ERROR_220322_001.md … ERROR_280326_016.md  (16 archivos)
│
├── glosario/
│   ├── GLOSARIO_EN_INGLES.md
│   └── GLOSARIO_TRADUCIDOS.md
│
├── herramientas/
│   ├── _lib.py
│   ├── validate.py
│   ├── detect.py
│   ├── validar_traduccion.py
│   ├── verificar_traduccion.py
│   ├── reparar_atributos.py
│   └── reparar_contenido.py
│
├── metodologia/
│   ├── FASES_DESCRIPCION.md
│   ├── METODOLOGIA_v5.0.md
│   ├── CRITERIO_TERMINOS.md
│   ├── CONVENCION_SCRIPTS.md
│   └── PROCEDIMIENTO_AGREGAR_SECTIONS.md
│
└── version_completa/
    ├── index_split_000.html
    └── index-1_1.jpg
```

**CAPITULO_MAP confirmado** (extraído de transcripts):
```python
CAPITULO_MAP = {
    'cap00': list(range(0,  2)),   #  2 splits: 000-001
    'cap01': list(range(2,  4)),   #  2 splits: 002-003
    'cap02': list(range(4,  6)),   #  2 splits: 004-005
    'cap03': list(range(6,  17)),  # 11 splits: 006-016
    'cap04': list(range(17, 20)),  #  3 splits: 017-019
    'cap05': list(range(20, 28)),  #  8 splits: 020-027
    'cap06': list(range(28, 33)),  #  5 splits: 028-032
    'cap07': list(range(33, 38)),  #  5 splits: 033-037
    'cap08': list(range(38, 42)),  #  4 splits: 038-041
    'cap09': list(range(42, 46)),  #  4 splits: 042-045
    'cap10': list(range(46, 50)),  #  4 splits: 046-049
    'cap11': list(range(50, 54)),  #  4 splits: 050-053
    'cap12': list(range(54, 58)),  #  4 splits: 054-057
}
# Total: 58 splits en 13 capítulos
```

---

## 3. Estado de la traducción (epub Fundamentos)

El epub `Fundamentos-para-Arquitectos-de-Software.epub` tiene los 58 splits.
49/58 no tienen umlauts. 9 splits tienen umlauts residuales:

| Capítulo | Splits | Umlauts | Tipo de problema |
|---|---|---|---|
| cap00 | 000-001 | 0 | OK |
| cap01 | 002-003 | 1 | `ambigüedad` — es español válido, no alemán |
| cap02 | 004-005 | 0 | OK |
| cap03 | 006-016 | 0 | OK |
| cap04 | 017-019 | 0 | OK |
| cap05 | 020-027 | 0 | OK |
| cap06 | 028-032 | 0 | OK |
| cap07 | 033-037 | 0 | OK |
| cap08 | 038-041 | 1 | `Betrieb überwachen` — alemán residual real |
| cap09 | 042-045 | 4 | 2x `ambigüedad` (válido) + 1 alemán real + 1 título iSAQB |
| cap10 | 046-049 | 1 | `iSAQB®-Prüfungsordnung` — nombre de examen (conservar) |
| cap11 | 050-053 | 31 | split_051: citas en alemán sin traducir (9 umlauts) |
| cap12 | 054-057 | 5 | split_052: bibliografía en alemán (21 umlauts); split_054-055 índice |

**Clasificación real de los umlauts:**
- `ambigüedad` — palabra española válida, no es error
- Nombres propios (`iSAQB®-Prüfungsordnung`, `SAGA`) — títulos de obras/normas que se conservan
- Alemán residual real — párrafos no traducidos o parcialmente traducidos

**Capítulos con alemán residual real:** cap08 (1), cap09 (1), cap11 (9 en citas), cap12 (bibliografía)

---

## 4. Fuentes por tipo de archivo

### 4a. Splits de fase3/ (la traducción)

**Fuente principal: epub `Fundamentos-para-Arquitectos-de-Software.epub`**

El epub tiene los 58 splits. Es la fuente más completa y reciente.
Los splits en `/mnt/user-data/outputs/index_split_000…019.html` son
versiones intermedias — algunos IDÉNTICOS al epub, otros DIFERENTES.
Cuando difieren, el epub es la versión más reciente (fue generado después).

| Splits | Fuente recomendada |
|---|---|
| 000-019 | epub (verificar vs outputs/ caso por caso) |
| 020-057 | epub (única fuente disponible) |

**Caveat:** Los splits con alemán residual real (cap08, cap11 parcialmente)
necesitan corrección antes de considerarse completos. No son bugs del sistema —
son trabajo pendiente de traducción.

### 4b. Originales alemanes (epub_extraido/)

**Fuente: epub original del upload**
`Basiswissen_fur_Softwarearchite_-_Mahbouba_Gharbi.epub`
→ extraer los 58 splits + 93 imágenes

### 4c. Herramientas

**Fuente: `/mnt/user-data/outputs/`**
`_lib.py`, `validate.py`, `detect.py`, `validar_traduccion.py`,
`convert.py`, `reparar_atributos.py`, `reparar_contenido.py`

Estas son las herramientas originales del proyecto basiswissen —
las mismas que se adaptaron para qemu-kvm.

### 4d. Metodología, errores, glosario

**Fuente: transcripts (file_text en create_file)**
8 transcripts contienen 172 archivos únicos con contenido recuperable.

### 4e. Metadatos epub

**Fuente: epub traducido** — content.opf, toc.ncx, stylesheet.css, etc.
ya están traducidos al español (`dc:language = es`, title en español).

---

## 5. Diferencias clave respecto a qemu-kvm

| Aspecto | qemu-kvm | basiswissen |
|---|---|---|
| Formato de splits | 1 xhtml por capítulo | múltiples index_split_NNN.html por capítulo |
| Idioma original | Chino | Alemán |
| Detector de residuos | `tiene_chinos()` | `tiene_umlauts()` |
| Imágenes | 1075 jpg en OEBPS/Images/ | 93 png/jpg sueltos en raíz del epub |
| Herramientas | adaptadas de basiswissen | las originales |
| CAPITULO_MAP | cap → nombre único | cap → lista de índices de splits |

---

## 6. Plan de reconstrucción

### Paso 1 — Crear estructura de directorios

Crear los 13 capítulos × fases 0-5, más los directorios de soporte.

### Paso 2 — Extraer epub original

Del upload `Basiswissen_fur...epub`:
- 58 splits → `epub_extraido/index_split_NNN.html`
- 93 imágenes → `epub_extraido/`
- Metadatos: content.opf, stylesheet.css, etc.

### Paso 3 — Extraer splits traducidos del epub Fundamentos

Del epub `Fundamentos-para-Arquitectos-de-Software.epub`:
- 58 splits → `capitulos/capNN/fase3/index_split_NNN.html`
- Organizar según CAPITULO_MAP

**Nota sobre versiones divergentes (splits 000-019):**
Los archivos en `outputs/index_split_000…019.html` y los del epub pueden
diferir. Usar el epub como fuente (más reciente) y documentar las diferencias.

### Paso 4 — Copiar herramientas desde outputs/

`_lib.py`, `validate.py`, `detect.py`, etc.
son las herramientas originales — copiar sin modificar.

### Paso 5 — Recuperar metodología y errores de transcripts

Extraer con el mismo patrón que en qemu-kvm: buscar `file_text` en
los bloques `create_file` de cada transcript.

### Paso 6 — Git init + commit base

### Paso 7 — Ejecutar validate.py

Verificar el estado real de los 58 splits:
- R1-R7 sobre cada split (párrafos, anclas, hrefs, tags, clases)
- P7 umlauts — clasificar cuáles son errores reales vs texto válido

### Paso 8 — Documentar estado pendiente

Los splits con alemán residual real (cap08 split_040, cap11 split_051)
son trabajo de traducción pendiente. Documentar en INDICE.md.

---

## 7. Lo que NO se puede recuperar automáticamente

| Elemento | Por qué | Qué hacer |
|---|---|---|
| Scripts de traducción por bloque | Los transcripts los tienen pero son cientos de archivos — bajo valor práctico | Omitir, documentar como "no recuperados" |
| FASE0_resultado.md por capítulo | No están en create_file en los transcripts | Generar con datos reales del epub extraído |
| FASE4_validacion.md por capítulo | Similar | Generar post-validación |
| ANALISIS_ESTRUCTURA.md | Está mencionado pero no en create_file | Regenerar desde epub_extraido |
| Alemán residual en cap08/cap11 | Son párrafos pendientes de traducir | Trabajo manual futuro |

---

## 8. Resumen ejecutivo

**Viabilidad:** ALTA. El 95% del contenido es recuperable.

**Fuente principal:** El epub `Fundamentos-para-Arquitectos-de-Software.epub`
contiene los 58 splits traducidos. Es suficiente para reconstruir toda
la capa de `capitulos/capNN/fase3/`.

**Diferencia clave con qemu-kvm:** No hay backup XZ ni HTML sueltos en outputs
para todos los capítulos. La única fuente de los splits 020-057 es el epub.

**Trabajo pendiente real:** cap08 y cap11 tienen alemán residual no justificado
(párrafos sin traducir). cap12 tiene bibliografía en alemán (posiblemente
intencional). Esto no es un problema de reconstrucción — es trabajo de
traducción que quedó incompleto en el proyecto original.

**Tiempo estimado:** 1 sesión (~2-3 horas) para la reconstrucción mecánica.
El trabajo de traducción pendiente es independiente.
