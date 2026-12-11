# DonPiñaton

> A Python and Blender pipeline that turns a 3D boar model into life-size (1:1 scale) printable templates for a hollow paper-and-cardboard piñata, tiled onto Mexican oficio sheets.

🇪🇸 **Resumen:** plantilla a escala real para armar una piñata hueca de jabalí, de papel y cartón, a partir de un modelo 3D. La coronilla queda a 1 m del suelo.

## What it is

The repository name on GitHub is `DonPi-aton`: the ñ could not be kept in the URL, so a hyphen takes its place.

The pipeline takes a mesh whose faces were already dissolved at 30°, scales it so the top of the head sits 1 m above the floor, unfolds it with triangular tabs onto a cardboard sheet at 1:1 scale, and packs the pieces into Mexican oficio sheets (216 × 340 mm). Pieces that fit on a sheet stay whole; pieces that do not fit are split into a mosaic. Blank pieces are not printed, and pieces that do not fill a sheet are grouped with others.

## Print and assemble

Two PDFs are included, both on Mexican oficio paper (216 × 340 mm). Print them at 100 % without "fit to page". Both have the same number of pages.

The full-colour skin, to be printed completely:

`salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio.pdf`

The inner guide is the same unfold, mirrored and line-only. Print it page by page, as needed:

`salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio_interior.pdf`

The top of the head is at 1.00 m. With the mount, the assembled figure is 1.31 m tall, 1.78 m long and 1.50 m wide. Every skin page is marked `JABALI100`. Page 1 carries a centred 100 mm square, the assembled figure and the instructions. Assembly steps are in the [manual](docs/MANUAL.md) (Spanish); paper and cardboard are covered in [materials](docs/MATERIALES.md) (Spanish).

The model is "boar block anim" by [blam](https://sketchfab.com/Blam577895), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Details are in the [credits](docs/CREDITOS.md) (Spanish).

## Requirements

Blender 5.3 (the unfold step runs inside Blender) and the system Python 3 with `pypdf` and `pillow` (the mosaic step). See [docs/EJECUCION.md](docs/EJECUCION.md) (Spanish) for the commands to regenerate the template.

## Documentation

All documents below are written in Spanish.

| Document | What it covers |
| --- | --- |
| [docs/FLUJO.md](docs/FLUJO.md) | From the mesh to the oficio mosaic |
| [docs/MANUAL.md](docs/MANUAL.md) | Printing, scaling, gluing, cutting and assembling |
| [docs/EJECUCION.md](docs/EJECUCION.md) | Commands to regenerate the template |
| [docs/MATERIALES.md](docs/MATERIALES.md) | Paper, cardboard, tape and glue |
| [docs/CREDITOS.md](docs/CREDITOS.md) | Author, CC BY 4.0 licence and changes to the model |

## Repository contents

- `scripts/jabali_cabeza_1m.py` scales the already-dissolved boar so the top of the head is at 1 m and unfolds it.
- `scripts/generar_plantilla_dodo.py` is the unfolder used by that script: palette, triangular tabs and cardboard sheet.
- `scripts/io_export_paper_model.py` opens the mesh at 1:1 scale. Assembly arrows stay inside the cut line. Convex folds are marked `AFUERA` (outside) and concave folds `ADENTRO` (inside).
- `scripts/marcas_doblez.py` draws those fold marks.
- `scripts/insertar_puntos.py` adds three points to each triangle to pin needles and align the back side.
- `scripts/mosaico_doble.py` does the packing. With `--hoja oficio` it fills 216 × 340 mm sheets without changing the scale, skips empty pieces and groups pieces that do not fill a sheet.
- `scripts/guia_interior.py` produces the inner guide: the same PDF, mirrored and without texture, for aligning the back side.
- `salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/` holds the template.
- `modelos/jabali/` holds the mesh at that scale.

## Tags

`v0.5.0` is this boar: top of the head at 1 m, Mexican oficio sheets, packing that fills each sheet, arrows inside the cut line, `AFUERA` and `ADENTRO` folds, and three points per triangle.

`v0.6.0` separates the inner guide: the same unfold, mirrored and line-only, page by page, so the back side is printed only where needed.

---

## Documentación en español

<details>
<summary>Versión original en español</summary>

## DonPiñaton

Plantilla a escala real para armar una piñata hueca de jabalí, de papel y cartón, a partir de un modelo 3D. La coronilla queda a 1 m del suelo.

La carpeta local se llama DonPiñaton. En GitHub el repositorio quedó como [CuevazaArt/DonPi-aton](https://github.com/CuevazaArt/DonPi-aton): el nombre con eñe no se pudo conservar en la URL y el guion ocupa su lugar.

El flujo es este: la malla ya disuelta a 30° se escala para que la coronilla quede a 1 m, las solapas salen en triángulo, el desdoble va a lámina de cartón a escala 1:1 y el curado llena hojas de oficio mexicano. La isla que cabe sale entera. La que no cabe se parte en mosaico. Un trozo sin dibujo no se imprime, y el que no llena la hoja se junta con otros.

### Para armar

Hay dos PDF, en oficio mexicano (216 × 340 mm), al 100 % y sin ajustar a la página. Tienen el mismo número de hojas.

La piel, a color, se imprime completa:

`salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio.pdf`

La guía interior es el mismo desdoble en espejo y solo con líneas. Se imprime a criterio, hoja por hoja:

`salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio_interior.pdf`

La coronilla queda a 1.00 m. Con la montura el alto es 1.31 m, el largo 1.78 m y el ancho 1.50 m. Cada hoja de la piel dice `JABALI100`. La hoja 1 trae el cuadrado de 100 mm centrado, la figura armada y las instrucciones. El armado está en [el manual](docs/MANUAL.md). Papel y cartón están en [materiales](docs/MATERIALES.md).

El modelo es «boar block anim» por [blam](https://sketchfab.com/Blam577895), [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). El detalle está en [créditos](docs/CREDITOS.md).

### Documentos

| Documento | Para qué |
| --- | --- |
| [docs/FLUJO.md](docs/FLUJO.md) | De la malla al mosaico en oficio |
| [docs/MANUAL.md](docs/MANUAL.md) | Imprimir, cuadrar, pegar, cortar y armar |
| [docs/EJECUCION.md](docs/EJECUCION.md) | Comandos para volver a generar la plantilla |
| [docs/MATERIALES.md](docs/MATERIALES.md) | Papel, cartón, cinta y pegamento |
| [docs/CREDITOS.md](docs/CREDITOS.md) | Autor, licencia CC BY 4.0 y cambios sobre el modelo |

### Qué hay en el repositorio

- `scripts/jabali_cabeza_1m.py` escala el jabalí ya disuelto para que la coronilla quede a 1 m y lo desdobla.
- `scripts/generar_plantilla_dodo.py` es el desdoblador que usa ese script: paleta, solapa triangular y lámina de cartón.
- `scripts/io_export_paper_model.py` abre la malla a escala 1:1. La flecha de armado queda dentro del corte. El doblez convexo sale como `AFUERA` y el cóncavo como `ADENTRO`.
- `scripts/marcas_doblez.py` dibuja esas señas.
- `scripts/insertar_puntos.py` pone tres puntos en cada triángulo para clavar agujas y calzar el reverso.
- `scripts/mosaico_doble.py` es el curado. Con `--hoja oficio` llena hojas de 216 × 340 mm sin cambiar la escala. Omite el trozo vacío y junta los que no llenan la hoja.
- `scripts/guia_interior.py` saca la guía interior: el mismo PDF en espejo y sin textura, para calzar el reverso.
- `salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/` es la plantilla.
- `modelos/jabali/` guarda la malla de esa escala.

### Etiqueta

`v0.5.0` es este jabalí: coronilla a 1 m, oficio mexicano, curado que llena la hoja, flechas dentro del corte, dobleces `AFUERA` y `ADENTRO`, y tres puntos por triángulo.

`v0.6.0` separa la guía interior. Es el mismo desdoble en espejo y solo con líneas, hoja por hoja, para imprimir el reverso solo donde hace falta.

</details>
