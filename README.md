# DonPiñaton

> **English summary.** DonPiñaton turns a 3D model of a boar into a life-size, printable
> papercraft template for a hollow piñata made of paper and cardboard (crown at 1 m, 1.31 m
> tall with the saddle). A Python pipeline (Blender scripts + `pypdf`/Pillow) rescales the
> mesh, unfolds it 1:1 with triangular glue tabs and `AFUERA`/`ADENTRO` fold marks, and packs
> the result into 191 Mexican-legal sheets (216 × 340 mm) that can be printed at home and taped
> into a cardboard template. The model is a CC BY 4.0 derivative; credits below.

Plantilla a escala real para armar una piñata hueca de jabalí, de papel y cartón, a partir de un
modelo 3D. La coronilla queda a 1 m del suelo. Es un proyecto de **generación procedural de
documentos de fabricación**: entra una malla, sale un PDF que cualquiera puede imprimir en una
impresora doméstica.

La carpeta local se llama DonPiñaton. En GitHub el repositorio quedó como
[CuevazaArt/DonPi-aton](https://github.com/CuevazaArt/DonPi-aton): el nombre con eñe no se pudo
conservar en la URL y el guion ocupa su lugar.

## Qué problema resuelve

Una piñata de 1 m no cabe en una hoja, y las herramientas de "papercraft" suelen asumir piezas
pequeñas. Aquí hay que lograr cuatro cosas a la vez:

1. **Escala real 1:1**, medida en el modelo (la coronilla a 1.00 m).
2. **Imprimible en casa**: hojas de oficio mexicano (216 × 340 mm), sin ajustar a la página.
3. **Poco desperdicio de papel**: el trozo sin dibujo no se imprime y los trozos que no llenan
   una hoja comparten hoja con otros.
4. **Armable por una persona**: cada doblez dice si es `AFUERA` o `ADENTRO`, cada arista lleva
   número y cada triángulo trae tres puntos para calzar una guía por el reverso.

## Para armar (resultado)

Hay dos PDF con el mismo número de hojas (191, verificado en los archivos del repositorio),
en oficio mexicano, al 100 %:

- La piel, a color, se imprime completa:
  `salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio.pdf`
- La guía interior es el mismo desdoble en espejo y solo con líneas; se imprime a criterio,
  hoja por hoja:
  `salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio_interior.pdf`

Medidas: coronilla a 1.00 m; con la montura el alto es 1.31 m, el largo 1.78 m y el ancho
1.50 m. El modelo se divide en 15 piezas (cuerpo, cola, montura y cuatro patas en muslo,
canilla y pie) con un área total de cartulina de 6.87 m², cerca de 3.3 láminas de
1.22 × 2.44 m. La hoja 1 trae el cuadrado de 100 mm para comprobar la escala, la figura armada
y las instrucciones. El armado está en [el manual](docs/MANUAL.md) y los insumos en
[materiales](docs/MATERIALES.md).

## Arquitectura del pipeline

```mermaid
flowchart LR
    M[("modelos/jabali/*.blend<br/>malla disuelta a 30°")] --> J["jabali_cabeza_1m.py<br/>escala: coronilla a 1 m"]
    J --> G["generar_plantilla_dodo.py<br/>paleta · solapa triangular · cartón"]
    G --> E["io_export_paper_model.py<br/>desdoblador (add-on de Blender)"]
    E --> MD["marcas_doblez.py<br/>AFUERA / ADENTRO + flechas"]
    E --> P[("PDF por pieza<br/>escala 1:1 en lámina de cartón")]
    P --> IP["insertar_puntos.py<br/>3 puntos por triángulo"]
    IP --> MO["mosaico_doble.py<br/>curado en hojas de oficio"]
    MO --> PIEL[("mosaico_oficio.pdf<br/>+ MOSAICO.txt")]
    PIEL --> GI["guia_interior.py<br/>espejo, solo líneas"]
    GI --> GUIA[("mosaico_oficio_interior.pdf")]
```

Las dos primeras etapas corren dentro de Blender (`bpy`); `insertar_puntos.py`,
`mosaico_doble.py` y `guia_interior.py` corren en el Python del sistema con `pypdf` y Pillow.
El flujo completo, paso a paso, está en [docs/FLUJO.md](docs/FLUJO.md).

## Stack

Python 3 · Blender (`bpy`, `bmesh`, Cycles para hornear la textura) · add-on *Export Paper Model*
· `pypdf` · Pillow · PDF generado a nivel de contenido (operadores de dibujo escritos a mano).

## Cómo volver a generar la plantilla

Los comandos exactos están en [docs/EJECUCION.md](docs/EJECUCION.md). En resumen, desde la raíz
del repositorio (el repositorio documenta rutas de Windows para Blender 5.3):

```bash
# 1. Desdoblar la malla (dentro de Blender)
blender --background --python scripts/jabali_cabeza_1m.py

# 2. Postproceso en el Python del sistema (pip install pypdf pillow)
python scripts/insertar_puntos.py
python scripts/mosaico_doble.py \
  --origen salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja \
  --destino salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/mosaico_oficio.pdf \
  --hoja oficio
python scripts/guia_interior.py
```

## Pruebas

El repositorio **no tiene pruebas automáticas ni CI**. La verificación es de resultado:
`MOSAICO.txt` lista cada hoja y la hoja 1 incluye un cuadrado de 100 mm que se mide a mano para
detectar si la impresora escala. Revisión puntual al preparar esta documentación (en Linux, sin
Blender): ejecutar `mosaico_doble.py` y `guia_interior.py` sobre los PDF por pieza del
repositorio reproduce 191 hojas, el mismo número que los PDF publicados. Los pasos que dependen
de Blender no se pudieron reejecutar.

## Decisiones de diseño y trade-offs

- **Escala medida en el cuerpo, no en la montura.** La coronilla es el punto más alto del cuerpo
  en el 30 % delantero desde el hocico; así "1 m" significa lo mismo en cualquier variante del
  modelo, y la montura puede sobresalir (alto total 1.31 m).
- **Solapas triangulares.** Se quita el lado corto exterior y la base sigue siendo el doblez;
  la malla no se modifica. La solapa mide 12 mm.
- **Disolución de caras casi coplanares a 30°** (`disolver_planos`): la malla entra simplificada,
  con menos caras que desdoblar, a costa de piezas grandes que ya no caben en una hoja y por eso
  se parten en mosaico.
- **Mosaico con solape de 15 mm y claves en las esquinas** (una clave como `AA18` se junta con
  `AA18`) para poder reordenar hojas mezcladas.
- **Curado orientado a gastar menos papel**: omite trozos vacíos y junta trozos pequeños en una
  hoja; el costo es un empaquetado más complejo (`mosaico_doble.py` es el script más largo después
  del add-on).
- **Textura sin solapas.** Las solapas quedan sin imagen para que se lean el corte, el doblez y
  el número. La textura se hornea a 110 ppp desde un atlas original de 512 px, por lo que la
  imagen de la piel es de baja resolución.
- **Postproceso de PDF a bajo nivel.** Los puntos, el espejo y el quitar textura se hacen con
  `pypdf` y expresiones regulares sobre los operadores de dibujo. Evita volver a desdoblar en
  Blender para cada ajuste, pero es frágil si cambia el formato que escribe el add-on.
- **Una palabra por entrega** (`JABALI100` en cada hoja) para distinguir hojas mezcladas o
  volteadas.

## Limitaciones conocidas

- Los scripts asumen Blender 5.3 y rutas de Windows; no hay un instalador ni contenedor.
- `scripts/generar_plantilla_dodo.py` conserva de una versión anterior una ruta absoluta local al
  modelo del dodo (que ya no está en el repositorio) y medidas de hoja carta; el flujo vigente es
  el del jabalí.
- Sin pruebas automáticas ni CI.

## Roadmap (propuesto)

- [ ] Pruebas automáticas para el empaquetado del mosaico (invariantes: cobertura total de la
  isla, solapes, número de hojas).
- [ ] Parametrizar rutas y tamaño de hoja en un solo archivo de configuración.
- [ ] Soportar más modelos además del jabalí.
- [ ] Contenedor o script de instalación para el entorno de Blender.

## Qué aprendí

- A manejar la geometría de un desdoble: aristas convexas y cóncavas, solapas y orientación
  de las piezas.
- A generar y reescribir PDF a nivel de operadores de dibujo, y los límites de hacerlo.
- Que un problema físico (papel, impresora, pegamento) impone restricciones de diseño que el
  software tiene que modelar: medir la escala en cada hoja, claves para reordenar, menos
  desperdicio.
- A documentar un flujo reproducible para alguien que no es desarrollador (manual de armado y
  lista de materiales).

## Documentos

| Documento | Para qué |
| --- | --- |
| [docs/FLUJO.md](docs/FLUJO.md) | De la malla al mosaico en oficio |
| [docs/MANUAL.md](docs/MANUAL.md) | Imprimir, cuadrar, pegar, cortar y armar |
| [docs/EJECUCION.md](docs/EJECUCION.md) | Comandos para volver a generar la plantilla |
| [docs/MATERIALES.md](docs/MATERIALES.md) | Papel, cartón, cinta y pegamento |
| [docs/CREDITOS.md](docs/CREDITOS.md) | Autor, licencia CC BY 4.0 y cambios sobre el modelo |

## Qué hay en el repositorio

- `scripts/jabali_cabeza_1m.py` escala el jabalí ya disuelto para que la coronilla quede a 1 m y
  lo desdobla.
- `scripts/generar_plantilla_dodo.py` es el desdoblador que usa ese script: paleta, solapa
  triangular y lámina de cartón.
- `scripts/io_export_paper_model.py` abre la malla a escala 1:1. La flecha de armado queda dentro
  del corte. El doblez convexo sale como `AFUERA` y el cóncavo como `ADENTRO`.
- `scripts/marcas_doblez.py` dibuja esas señas.
- `scripts/insertar_puntos.py` pone tres puntos en cada triángulo para clavar agujas y calzar el
  reverso.
- `scripts/mosaico_doble.py` es el curado. Con `--hoja oficio` llena hojas de 216 × 340 mm sin
  cambiar la escala.
- `scripts/guia_interior.py` saca la guía interior.
- `salida/jabali/100cm_cabeza_carton_30grados_paleta_ceja/` es la plantilla.
- `modelos/jabali/` guarda la malla de esa escala.

## Créditos

El modelo es «boar block anim» por [blam](https://sketchfab.com/Blam577895),
[CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). El detalle y los cambios hechos están
en [créditos](docs/CREDITOS.md). `scripts/io_export_paper_model.py` es el add-on *Export Paper
Model* de Adam Dominec, que lleva el encabezado de licencia GPL-2.0-or-later; el resto de los
scripts es de este repositorio.

## Etiquetas

`v0.5.0` es este jabalí: coronilla a 1 m, oficio mexicano, curado que llena la hoja, flechas
dentro del corte, dobleces `AFUERA` y `ADENTRO`, y tres puntos por triángulo.

`v0.6.0` separa la guía interior. Es el mismo desdoble en espejo y solo con líneas, hoja por
hoja, para imprimir el reverso solo donde hace falta.

## Autor

Juan Cuevaz — Mos Ex Machina.

## Licencia

El código y las plantillas propias de este repositorio se publican bajo licencia MIT (ver `LICENSE`). El modelo 3D original («boar block anim», de blam) sigue bajo CC BY 4.0; ver `docs/CREDITOS.md`.
