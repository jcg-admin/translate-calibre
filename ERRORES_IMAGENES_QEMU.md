# Análisis de errores: imágenes en qemu-kvm-traduccion
# Fecha del análisis: 2026-04-03
# Fuente: revisión exhaustiva de todos los transcripts del proyecto

---

## Contexto del proyecto

Libro: QEMU/KVM源码解析与应用 (Li Qiang, 2020)
Traducción: chino → español mexicano técnico
Estructura epub original:
- 13 capítulos xhtml en `epub_extraido/OEBPS/Text/`
- 1075 imágenes jpg en `epub_extraido/OEBPS/Images/`
- Rutas originales en xhtml: `src="../Images/NNN_NN.jpg"`

---

## ERROR PRINCIPAL: rutas de imágenes temporales en los HTML de fase3

### Descripción

En la sesión del 2026-03-19 (cap08, transcript `2026-03-19-21-58-14`), al
preparar el HTML para descarga del usuario, se aplicó este reemplazo:

```python
contenido = contenido.replace('src="../Images/', 'src="/mnt/user-data/uploads/Images/')
```

Esta ruta `/mnt/user-data/uploads/Images/` solo existe durante la sesión activa
de Claude. No es una ruta relativa válida, no forma parte de ninguna estructura
de directorio portátil, y desaparece al terminar la sesión.

### Archivos afectados

Todos los capítulos entregados como archivos de descarga individuales desde cap08
en adelante tenían esta ruta temporal. El patrón se repitió en al menos:
- chapter006.html (entregado desde cap08/fase3)
- Posiblemente chapter007–chapter014 de las sesiones posteriores

### Por qué pasó

El objetivo inmediato era que las imágenes se vieran en el navegador del
usuario durante esa sesión. La ruta `/mnt/user-data/uploads/` era accesible
localmente en ese momento. No se consideró que el archivo HTML que se
descargaba llevaría esa ruta incrustada, inutilizándola fuera del contexto de
la sesión.

---

## ERROR SECUNDARIO: no se generó un epub

### Descripción

El entregable final del proyecto fue `version_completa/`, una carpeta con la
siguiente estructura:

```
version_completa/
  README.md
  cover.jpeg
  capitulos/     <- 13 HTML traducidos
  imagenes/      <- 1075 jpg del epub original
  estilos/       <- stylesheet.css + page_styles.css
```

Esta carpeta **no es un epub**. Un epub es un archivo ZIP con estructura
específica (`mimetype` primero sin compresión, `META-INF/container.xml`,
`package.opf`, etc.). Nunca se ejecutó ningún `zipfile` para empaquetar la
traducción en un archivo `.epub` válido.

### Consecuencia

Si el usuario intenta abrir `version_completa/` con un lector de epub (Kindle,
Calibre, Apple Books, etc.) no puede hacerlo. Solo puede abrir los HTML en un
navegador web.

---

## Lo que SÍ funcionó correctamente en version_completa

En la sesión del 2026-03-27 (transcript `2026-03-27-01-03-25`), al construir
`version_completa/`, las rutas de imágenes fueron corregidas correctamente:

```python
c = re.sub(r'src="../Images/', 'src="../imagenes/', c)
c = re.sub(r'src="[^"]*Images/', 'src="../imagenes/', c)
```

Y la verificación confirmó integridad total:

```
Imágenes en disco (imagenes/):         1075
Imágenes referenciadas en HTML:        1075
En ambos (OK):                         1075
Solo en disco (sin referenciar):       0
Solo en HTML (rotas, no existen):      0
```

Por capítulo:
- chapter005.html:  14 referencias
- chapter006.html: 128 referencias
- chapter007.html:  87 referencias
- chapter008.html: 115 referencias
- chapter009.html: 143 referencias
- chapter010.html:  83 referencias
- chapter011.html: 198 referencias
- chapter012.html: 213 referencias
- chapter013.html:  94 referencias
- chapter014.html:   0 referencias (apéndice, sin imágenes)

Es decir: dentro de `version_completa/`, las imágenes están correctamente
referenciadas y los HTML funcionan en navegador.

---

## Resumen de la situación real

| Entregable | Imágenes en rutas correctas | Abre en epub reader |
|---|---|---|
| Archivos chapXX.html descargados individualmente | NO (ruta `/mnt/user-data/`) | No aplica |
| version_completa/ (carpeta) | SÍ (`../imagenes/`) | No aplica |
| Epub empaquetado (.epub) | NO GENERADO | NO GENERADO |

---

## Qué se necesita para completar el entregable

Para tener un epub funcional hay que:

1. Partir de `version_completa/capitulos/*.html` (rutas ya correctas)
2. Copiar la estructura `epub_extraido/OEBPS/` a un directorio de construcción
3. Reemplazar los xhtml originales por los HTML traducidos
4. Renombrar `imagenes/` → `Images/` (o actualizar el `content.opf`)
5. Actualizar `content.opf`: título, idioma (`es`), fecha
6. Empaquetar con `zipfile`:
   - `mimetype` primero con `ZIP_STORED`
   - Resto con `ZIP_DEFLATED`

Este proceso es idéntico al usado en arc42-by-example-3ed-traduccion y está
documentado en ese proyecto.

---

## Lecciones para la metodología

1. Nunca reemplazar rutas de imágenes con rutas de sesión (`/mnt/user-data/`).
   Si se quieren ver en el navegador durante la sesión, servir desde la ruta
   relativa original o desde la ruta correcta del repo.

2. FASE 5 debe incluir verificación explícita de que los `src` de imágenes
   apuntan a rutas relativas válidas, no a rutas absolutas de sesión.

3. El entregable final de un proyecto de epub es un archivo `.epub`, no una
   carpeta de HTML. La generación del epub debe ser el último paso de FASE 5,
   no algo opcional.

4. La checklist de FASE 5 debe incluir:
   - `src` de imágenes = ruta relativa válida (no `/mnt/...`)
   - Archivo `.epub` generado y probado con `zipinfo`
   - `mimetype` es el primer entry y tiene `ZIP_STORED`
