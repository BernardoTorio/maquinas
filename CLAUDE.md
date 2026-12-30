# Máquinas Eléctricas · 2MB — I.E.S. Trinidad Arroyo (Palencia)

Web de clase para alumnos de FP de grado medio (16-17 años): apuntes y prácticas en PDF, animaciones HTML interactivas y tests. Se publica con **GitHub Pages** desde `main`, carpeta raíz: **https://bernardotorio.github.io/maquinas/** (repositorio `BernardoTorio/maquinas`, carpeta local `P:\instituto\maquinas`).

Es de la misma familia que la web de Automatismos (`BernardoTorio/automatismos`): **las webs se mueven igual**, para que los alumnos no tengan que aprender tres maneras. Para cambiar algo de aspecto o de navegación, primero se mira cómo está hecho allí (su `CLAUDE.md`, su `index.html` y su `test_diciembre.html`) y se copia y se adapta.

Los alumnos entran desde **códigos QR impresos en los apuntes**, que apuntan a `https://bernardotorio.github.io/maquinas/<archivo>.html`. Por eso:
- **Los nombres de archivo no se cambian nunca**: al corregir algo se sobrescribe el mismo archivo.
- **Las animaciones y los tests se quedan en la raíz.**
- **Los nombres de las pestañas (`#temas`, `#practicas`, `#animaciones`, `#tests`) no se cambian**: las animaciones y los tests vuelven a ellas.

## Estructura del repositorio
```
index.html             portada: «Ahora en clase», el curso tema a tema y las pestañas Apuntes, Prácticas, Animaciones y Tests
test_repaso.html       Test de iniciación 1 (40 preguntas)
test_repaso_2.html     Test de iniciación 2 (50 preguntas)
test_intermedio.html   Test intermedio (100 preguntas; las de la práctica, con la gráfica del ensayo de vacío)
test_intermedio_2.html Test intermedio 2 (100 preguntas sobre lo que explican las animaciones)
*.html                 una animación por archivo
temas/                 apuntes en PDF (T1_T3_Electromagnetismo_Transformadores_Maquinas.pdf, T4_Devanados_Maquinas.pdf, T5_Motores_electricos_Maquinas.pdf, T6_Variadores_Maquinas.pdf)
practicas/             P1_Maquinas.pdf, P1_Hoja_ensayos_Maquinas.pdf, P1_Resultados_4_trafos.pdf, Resumen_Practica1_Maquinas_2MB.pdf,
                       P2_Maquinas.pdf, P2_Plantilla_24_ranuras_Maquinas.pdf, P2_Plantilla_36_ranuras_Maquinas.pdf
.github/, .lycheeignore    revisión de enlaces al subir
subir.bat              publica todo con doble clic
.gitignore             *.zip y *.docx
```
- Apuntes y prácticas se suben **solo en PDF**; para actualizar uno, se sustituye el PDF con el **mismo nombre**.
- Cada página es **un solo `.html` con todo dentro** (CSS y JS); de fuera solo Google Fonts (Atkinson Hyperlegible). Todas con modo claro y oscuro.

## index.html (portada)
- Mismo aspecto que la de Automatismos: fondo de papel, sin sombras, raíl rojo «L» arriba y azul «N» abajo, números con forma de borne.
- Arriba, **«Ahora en clase»**: apuntes, práctica y animaciones (en orden) del tema que se está dando. Al pasar de tema solo se cambia **`var HOY = 4;`** (al principio del primer `<script>`): un tema o varios que se dan a la vez, entre corchetes (`[1, 3]`, que comparten apuntes). Con varios, el bloque junta sus apuntes (una vez si el PDF es el mismo), sus prácticas y una fila de animaciones por tema. Debajo, la lista `T` de los temas (apuntes, práctica y otros accesos).
- Pestañas: `#inicio` («Por temas», por defecto), `#temas` («Apuntes»), `#practicas`, `#animaciones` y `#tests`. Secciones con id `sec-inicio`, `sec-temas`… para que el navegador no salte al abrir con `#…`.
- **«Por temas»**: arriba el de `HOY` («ahora»), después el siguiente («lo siguiente») y luego los anteriores, el último arriba; los demás, debajo, en «Más adelante». **Prácticas** va en el mismo orden: cada práctica está en un `<div class="pblk" data-t="n">` con el número de su tema, y el guion las coloca solo.
- **Temas sin enlazar**: `var SIN_ANIM = [];` (debajo de `HOY`). Para ocultar las animaciones de un tema en Animaciones y en «Por temas», se añade su número. Las páginas siguen en la raíz.
- **Animaciones**: un desplegable por tema (abiertos los de `HOY`). Las tarjetas salen de la lista `ANIM` (archivo, título, descripción y puntos de los apuntes): para añadir una animación, una línea ahí. El número de la tarjeta lo pone `etq()`: **T y su punto de los apuntes** («T3.15», «T1.2 y 1.3», «T1.3 a 1.5»).
- **Prácticas**: debajo de los PDF y de «Qué les pasó a nuestros trafos», «Práctica 1 · animaciones del tema que te sirven» (lista `PRAC_T`: los cuatro ensayos del Tema 3, T3.15 a T3.18) y las herramientas del taller (`HERR`). Debajo, «Práctica 2 · Cálculo y construcción de un motor»: enunciado, las dos plantillas y, si el 4 no está en `SIN_ANIM`, «Práctica 2 · animaciones del tema que te sirven» (las 4 del Tema 4, `prt2`). Al añadir una animación de un tema, mirar si va en `PRAC_T`. **El solucionario de la Práctica 2 no se sube nunca** (está en el repositorio privado `provisional`).
- Prácticas y Apuntes: un recuadro por PDF con enlace `download`; si aún no está en el servidor, un `fetch HEAD` lo marca en gris como «próximamente» (también en «Ahora en clase» y en «Por temas»).
- **Marca «✓ vista»**: la pone la portada al tocar una tarjeta y cada animación al abrirse (también desde un QR). No se marca en los tests.
- En todas las páginas, la primera miga («Máquinas Eléctricas») lleva a `index.html`.
- **Letra delante del número (T, P, E)**, igual en las tres webs: **T** si explica un apartado del tema (`T3.15`), **P** si es de una práctica y **E** si es un ejercicio suelto (`E1`). Los de la Práctica 1 van en el orden de su tira: `P1.1` Nuestros trafos, `P1.2` Medir, `P1.3` Ajuste del hierro y `P1.4` Calculadora (lo llevan sus tarjetas, la última miga, el título y el botón «Siguiente»; en la tira y en «Ahora en clase» van con su nombre). La letra va en las tarjetas, en «Ahora en clase» (`ruta` y `chips`), en la tira, en la última miga, en el título y en el botón «Siguiente». Los tests no llevan letra. `tira_tema.py` ya lleva las etiquetas con T, pero no toca las migas de las páginas que ya tienen barra (si cambia una etiqueta, su miga se cambia a mano) y hay que mirar que no quite la P1.x del «Siguiente».

## Retoques de interfaz y distribución de la portada
Iguales en las cinco webs (automatismos, domotica, maquinas, RecuperacionAutomatismos y provisional). Solo en `index.html`: dos bloques de CSS al final del `<style>`, «retoques de interfaz (29/11/2026)» y «distribución (29/11/2026)». **Si se rehace o se copia la portada, no se pueden perder** (copia en `claude/automatismos/recuperacion_interfaz_estado.md`, proyecto «Materiales para instituto»).
- **Distribución**: tarjetas (`.cards2`) en **4 columnas en el ordenador** (desde 1000 px; la página pasa de 860 a 1180 px) y **2 en el móvil**, con el número arriba y el título y la descripción debajo («es una web de clase, tiene que organizar conocimientos, debe ser seria»).
- **Retoques**: accesos de cada tema a 44 px; al pulsar, los botones **se hunden 2 px, como un pulsador del aula**, y las tarjetas cambian de fondo; títulos con `text-wrap: balance`; foco de teclado con el **recuadro amarillo de un pulsador fijado** (`#F2B400`); por la barra verde de «Ahora en clase» y del tema de ahora bajan **los puntos amarillos de la corriente** (`#FFE28A`). Con «reducir movimiento», ni se hunden ni se mueven.
- No aplicado (cambia el aspecto; lo decide el profesor): radios concéntricos, sombras en vez de bordes y letra más fina en Mac.

## Lo que se guarda en el navegador
`bernardotorio.github.io` es el mismo sitio para todas las webs, así que aquí **todas las claves de `localStorage` empiezan por `maq-`**: `maq-tema` (claro u oscuro), `maq-visto:<archivo>`, `maq-testProg:<archivo>` (test a medias) y `maq-testModo` (último modo de los tests).

## Tests
Los cuatro llevan el motor de los de Automatismos (`DATA`, `IMGS`, `show`, `paint`, `answer`, `result`).
- Mapa de preguntas a la izquierda (verde, rojo, gris) y «Cómo vas» a la derecha; por debajo de 1240 px de ancho, una barra abajo que abre el mapa.
- Se salta con anterior / siguiente, −10 / +10, el mapa, ← → y AvPág / RePág. Se puede terminar con preguntas sin contestar: no cuentan en la nota y después se pueden hacer «las que faltan».
- El **test a medias se guarda solo en ese navegador**: al volver, «Seguir donde lo dejé» o «Borrarlo». Se borra al terminarlo entero.
- Al fallar, el mensaje dice «La buena es la opción C».
- Pantalla de inicio como la de `test_diciembre.html` de Automatismos: **En orden** (en bloques de 25 o todas), **Al azar** (temas, tipo de pregunta si hay más de uno, dificultad y cuántas) y **Por tema** (un grupo por tema o práctica y, dentro, cada punto de los apuntes, de `q.t`); recuerda el último modo. El script del tema va en `<head>`.
- **«En orden»** coincide con el test en papel: mismo número y mismas letras (el orden de las respuestas está en `q.o`). Si se cambia una pregunta, se cambia también su Word en papel.
- **Letras en los puntos de medida**: hoy no hacen falta (ninguna pregunta mide con el polímetro sobre un dibujo). Si algún día las hay, como en Automatismos: letra en bolita amarilla (sin I, L, N ni O) en cada tornillo que se usa, `Ⓐ`, `Ⓑ`… en `DATA`, y el «¿Por qué?» empieza diciendo qué tornillo es.
- Vuelven a `index.html#tests` (botón, Esc y Retroceso).

### Cómo se escriben las preguntas de un test (lo pidió el profesor)
Vale para **todo test que se pida**, en la web, en papel o en un examen, y es igual en las tres asignaturas:
- **De los repasos ya hechos, como mucho 20 de cada 50** (el 40 %). Las demás se crean **nuevas pero parecidas**: otra situación, otro punto de medida u otros datos. Cambiar solo los nombres de los aparatos no es una pregunta nueva.
- **La letra buena va repartida**: no hace falta el mismo número de cada una, pero no se puede repetir siempre la misma.
- **La buena no es siempre la más larga**: como mucho en el 30 % de las preguntas. Tampoco siempre la más corta.
- **En los exámenes, cada fallo resta la mitad de lo que vale un acierto**; las preguntas en blanco no restan. El examen lo dice con estas palabras: «Cada acierto vale 0,04 puntos; cada fallo resta la mitad (0,02); las preguntas en blanco no restan» (con los puntos que toquen).
- Las tres primeras **se cuentan con un programa** antes de entregar el test.

## Animaciones
Se enseñan las de los Temas 1, 3, 4, 5 y 6 y las de la Práctica 1.

| Grupo | Paso | Archivo | Qué muestra |
|---|---|---|---|
| Tema 1 | 1.2 | `imanes_lineas.html` | Un imán, dos que se atraen y dos que se repelen; líneas, limaduras y brújula |
| Tema 1 | 1.2 y 1.3 | `flujo_induccion.html` | **Isométrica**: imán de pie y hoja cuadriculada; una ventana cuenta las líneas: flujo (total) e inducción (por cuadradito); «De lado» o «Desde arriba» |
| Tema 1 | 1.3 a 1.5 | `circuito_magnetico.html` | **Isométrica**: fuente, bobina y núcleo; corriente, espiras, longitud, grosor, hierro o aire y entrehierro; las cuatro barras y la mano derecha |
| Tema 1 | 1.6 | `campo_corriente.html` | **Isométrica**: cable, espira y bobina con brújulas sobre la hoja del corte; «En perspectiva» o «Ver el corte» (con ⊙ y ⊗); mano derecha |
| Tema 1 | 1.7 | `fuerza_conductor.html` | **Isométrica**: los dos polos y un cable colgado (campo, corriente y fuerza) o una espira con colector y escobillas que gira; gráfica del sentido de la corriente y cámara lenta; «Ver el corte»; mano izquierda |
| Tema 1 | 1.8 | `induccion.html` | **Isométrica**: imán que entra en una bobina con galvanómetro, electroimán con alterna o continua frente a otra bobina y alternador con anillos rozantes y bombilla; «entra» / «sale»; gráfica de tensión |
| Tema 1 | 1.9 | `curva_magnetizacion.html` | Zona recta, codo y saturación de cada material |
| Tema 1 | 1.10 | `histeresis.html` | Ciclo de histéresis, remanencia, materiales blandos y duros |
| Tema 1 | 1.11 | `foucault.html` | Núcleo macizo frente a núcleo de chapas |
| Tema 3 | 3.12 | `trafo_funcionamiento.html` | **Isométrica**: núcleo de chapas, primario y secundario, flujo, «entra» / «sale» en cada bobina; elevador o reductor; prueba con continua; «De frente» |
| Tema 3 | 3.13 | `homologos.html` | Dónde va el punto; cuatro bobinas de 50 V en serie |
| Tema 3 | 3.14 | `tipos_trafo.html` | El dibujo de cada tipo y modo examen |
| Tema 3 | 3.15 | `ensayo_vacio.html` | Ensayo de vacío: aula, trafo típico y trafo de 1 MW |
| Tema 3 | 3.16 | `ensayo_cortocircuito.html` | Ensayo de cortocircuito |
| Tema 3 | 3.17 | `ensayo_carga.html` | Ensayo de carga: caída de tensión y rendimiento |
| Tema 3 | 3.18 | `aislamiento.html` | Las tres medidas con el megóhmetro |
| Tema 4 | 4.4 a 4.17 | `dev_calculos.html` | Las cuentas paso a paso (Kpq, U, paso o amplitud, tabla de principios) y si se puede hacer; 12, 18, 30 y 48 ranuras |
| Tema 4 | 4.11 y 4.12 | `dev_imb1_bobinas.html` | Imbricados de simple capa, de la tabla a la caja |
| Tema 4 | 4.13 | `dev_imb2_bobinas.html` | Imbricados de doble capa, de la tabla a la caja; V y W simplificadas o enteras |
| Tema 4 | 4.14 a 4.16 | `dev_conc_grupos.html` | Concéntricos, de la tabla a la caja: por polos o polos consecuentes |
| Tema 4 | 4.18 2D | `dev_montaje.html` | Del esquema al estator: el material (se toca cada pieza) y el montaje paso a paso; la plantilla se enrolla hasta el estator visto de frente; 12 ranuras con soldaduras o 24 sin soldar |
| Tema 4 | 4.18 3D | `dev_montaje_iso.html` | **Isométrica** (la sexta de la tira): el ejemplo de 24 ranuras sin soldar en perspectiva, 12 pasos; cabezas por pisos con separador, puentes por fuera de las cabezas, cada uno a su radio, y salidas con cinta de carrocero; «De frente» |
| Tema 4 | 4.19 | `dev_sentido.html` | Cuidar el sentido al construir las bobinas (la séptima de la tira): repaso del campo de un cable y de una bobina y los 4 polos de una fase; en el taller, bobinadora hacia el mismo lado, principio con cinta de carrocero, cinta aislante, la mesa y meter desde el lado de la caja; cada paso con «¿y si no…?» |
| Tema 5 | 5.1 | `motor_generador.html` | Motor o generador: coche eléctrico (acelerar, soltar el pedal, bajar un puerto) y central de bombeo; reto |
| Tema 5 | 5.3 | `partes_motor.html` | **3D** (three.js, unos 600 KB): el motor se abre a lo largo del eje, se gira y se toca cada pieza; jaula o rotor bobinado y jaula sin chapas |
| Tema 5 | 5.4 | `campo_giratorio.html` | **Isométrica**: campo giratorio con 2, 4 o 6 polos, de 1 a 60 Hz, cámara lenta o velocidad real, carga e intercambio de fases |
| Tema 5 | 5.4.2 a 5.8 | `curva_par.html` | Curvas de par e intensidad, deslizamiento, térmico |
| Tema 5 | 5.6 | `placa_bornes.html` | Estrella o triángulo según la placa y la red |
| Tema 5 | 5.7 | `arranques.html` | Directo, estrella-triángulo, arrancador suave y variador |
| Tema 5 | 5.9 | `averias_motor.html` | Un motor con una avería al azar (las 8 del 5.9): se observa, se lee la placa y se mide con polímetro V~ y Ω, megóhmetro y pinza |
| Tema 6 | 6.1 y 6.2 | `variador.html` | Partes del variador, marcha, rampas y curva V/f: 230 V a 50 Hz y 115 V a 25 Hz |
| Tema 6 | 6.1 | `variador_conexionado.html` | Omron MX2 monofásico del taller entre fase y neutro: S1 adelante, S2 atrás, potenciómetro y relé de fallo |
| Tema 6 | 6.3 | `cargas.html` | Par constante, cuadrático y potencia constante |
| Práctica 1 | Nuestros trafos | `problemas_trafos.html` | Qué les pasó a los 4 trafos, con los datos de sus hojas |
| Práctica 1 | Medir | `medir.html` | Calibre y micrómetro, con práctica al azar |
| Práctica 1 | Ajuste del hierro | `ajuste_hierro.html` | Cuántas chapas pide el paso 10 de cada trafo |
| Práctica 1 | Calculadora | `calculadora_trafo.html` | Calculadora de trafos con carrete de 40 × 40 mm |

### Reglas de las animaciones (todas)
- **Barra de arriba**, como la de Automatismos (`<header class="topbar">`): «← Volver al índice» (`.tbback`, 44 px, title «Volver al índice (tecla Esc)»), migas (`<nav class="crumbs"><span class="in">` con `<span class="sep">›</span>`: «Máquinas Eléctricas › Animaciones › Tema 3 › T3.15 Ensayo de vacío»; si no caben, se cortan por la izquierda; en el móvil, 620 px o menos, se esconden) y botón de modo claro/oscuro 🌙/☀️ (`.themebtn`, 44 px).
- **Modo claro/oscuro**: en `<head>`, antes del CSS, el script que lee `maq-tema` y solo acepta `light` o `dark` (un valor viejo, como `auto`, se ignora). El botón solo guarda al tocarlo.
- «← Volver al índice», **Esc** y **Retroceso** vuelven a la pestaña de la animación: `index.html#animaciones` o, las de la Práctica 1, `index.html#practicas`. Retroceso no actúa con el foco en un campo o un desplegable.
- Bajo la barra, la **tira del tema** (`.tnav`): «‹ anterior · Tema 3 · 4 de 7 · siguiente ›» y todos los pasos, con ✓ en los ya abiertos. En la Práctica 1, «‹ Anterior» y «Siguiente ›». En la última, «Fin ›» vuelve al índice.
- Al final, el botón grande **«Siguiente: 3.16 Ensayo de cortocircuito →»**; en la última, «Has llegado al final del Tema 3 · Volver a las animaciones →».
- Las explicaciones van en cajones debajo del dibujo, nunca en una columna lateral alta. Debajo de «Qué pasa» (cambia en cada momento), el cajón fijo **«Para qué sirve»**: dos o tres frases, lenguaje sencillo y sin fórmulas.
- Cada animación se marca como vista al abrirse (`maq-visto:<archivo>`).

### Al añadir, quitar o reordenar una animación
1. `index.html`: una línea en `ANIM` (o en `HERR`, si es una herramienta de la práctica).
2. La tira, **en todas las animaciones del grupo**, con `tira_tema.py` (proyecto «Materiales para instituto», `claude/herramientas/`): se añade la animación a `GRUPOS` y su texto a `PQS`, y `python3 tira_tema.py <carpeta>`. Regenera la tira y el botón «Siguiente» de todas y pone lo demás solo donde falte. La página nueva tiene que tener la barra de arriba (`<header class="topbar">`; si el guion busca todavía la barra vieja `.tbar` / `a.back`, hay que adaptarlo) y un cajón con `id="exp"` dentro de un `<div class="boxes">`.
3. Su fila en la tabla de arriba.

### Las generadas: no se editan a mano
Las **isométricas** (kit de Anatomy) y la **3D** (three.js) salen de generadores del proyecto «Materiales para instituto», que también les ponen la tira: si cambia la tira de su tema, se cambia en el generador y se regeneran, además de pasar `tira_tema.py` a las demás. Pautas, en las skills `animacion-isometrica` y `godogen-web-3d`. Sustituyen a versiones 2D con el mismo nombre (siguen en el historial de git). El dibujo se hace en la página porque cambia con los mandos; las cuentas, la gráfica y los textos son los de la 2D.
- **Tema 1** (`flujo_induccion`, `circuito_magnetico`, `campo_corriente`, `fuerza_conductor`, `induccion`): `claude/maquinas/T1_iso/`, tira en `marco_t1.mjs` (lista `TIRA`); cómo se regeneran, en `claude/maquinas/T1_iso_estado.md`.
  - 1.2 y 1.3: la cámara gira hasta «Desde arriba» (Espacio). 1.3 a 1.5: el núcleo cambia de largo, grosor y forma; se abre con la fuente conectada (2 A); tocar el dibujo, el botón o Espacio la conecta o desconecta; la mano derecha va en un cajón aparte; el corte de aire se dibuja más ancho que los 2 mm de las cuentas (lo dice el pie).
  - 1.6: la hoja gris es el corte (la mesa que atraviesa el cable y una hoja de pie que corta por la mitad la espira y la bobina); «Ver el corte» deja el dibujo de los apuntes. **Como en un trafo, el principio y el final de la bobina (y de la espira) salen los dos por arriba**, con flecha roja y «entra» / «sale», que cambian con «Cambiar el sentido» (lo pidió el profesor). La mano derecha, en su cajón.
  - 1.7: cable con las tres flechas de la mano izquierda (campo azul, corriente roja, fuerza verde); espira con colector (dos medias cañas) y escobillas, lados **a** y **b** con flechas rojas, **gráfica «Sentido de la corriente»** (por los cables de las escobillas siempre igual; por el lado a, cambia cada media vuelta) y **«Cámara lenta»** (× 0,25) (lo pidió el profesor).
  - 1.8: las bobinas llevan el principio y el final hacia abajo, al aparato, con flecha roja y «entra» / «sale»; el sentido del bobinado da los polos de la ley de Lenz como en la 2D. El alternador lleva **anillos rozantes** (no colector), lados a y b y bombilla. En la 1 y la 2 el botón de la vista es «De frente»; en el alternador, «Ver el corte».
- **Tema 3** (`trafo_funcionamiento`): `claude/maquinas/T1_iso/iso_trafo.mjs`, tira en `marco_t3.mjs`; cómo se regenera, en `claude/maquinas/T1_iso_estado.md`. **El principio y el final de cada bobina salen los dos por arriba, hacia fuera**, con flecha y «entra» / «sale» (rojo en el primario, verde en el secundario): la corriente entra por el principio del primario y sale por el principio del secundario, que son los homólogos de la T3.13. Cada vuelta dibujada son unas 40 espiras.
- **Tema 4** (`dev_montaje_iso`): `maquinas/montaje_estator/iso/iso_montaje.mjs` (proyecto «Materiales para instituto»), marco y tira en `marco_t4iso.mjs` (después, `tira_tema.py`); cómo se regenera, en `montaje_iso_estado.md`. Los puentes van por fuera de las cabezas, encima de la chapa, para que se vea su cruce, y debajo del dibujo (ancho) van los 4 grupos de la fase como salen del molde, con los extremos hacia abajo y la ranura de cada lado; la leyenda, a la derecha (lo pidió el profesor).
- **Tema 5** (`partes_motor`, 3D, y `campo_giratorio`, isométrica; las eligió el profesor entre dos versiones de cada una): `claude/maquinas/T5_3d_iso/`, tira en `marco_maq.mjs`; cómo se regeneran, en `claude/maquinas/T5_3d_iso_estado.md`. El campo giratorio se abre en «Cámara lenta» (2 polos a 50 Hz: una vuelta cada 8 s); a «Velocidad real», cuando gira demasiado rápido para verlo, las flechas se quedan transparentes y la jaula se ve como un borrón.

### Las del Tema 4 (devanados)
- **Cuatro, una por cosa que hacer** (lo pidió el profesor): las cuentas y una por tipo de devanado, cada una seguida de la tabla de principios a la caja de bornes. En la tira, debajo de cada número sale su nombre («Devanados imbricados de simple capa»…): grupo `t4` con `nombres=True` en `tira_tema.py`. `dev_imb1_uniones.html`, `dev_imb2_uniones.html` y `dev_conc_uniones.html` siguen en la raíz (por los QR) pero solo redirigen a la de su tipo, al primer paso de las uniones (`…#uniones`); no salen en la portada ni en la tira.
- Las cuatro salen de un mismo motor: `claude/maquinas/T4_animaciones.py` (proyecto «Materiales para instituto»; el JavaScript va dentro, en `FUENTES`). Se cambian allí y se regeneran con `python3 T4_animaciones.py <carpeta>` y después `python3 tira_tema.py <carpeta>`. **No editar a mano los `dev_*.html`.**
- **Ningún ejemplo es de la práctica** (24 y 36 ranuras): los hacen los alumnos. Las soluciones animadas de la práctica (D1 a D14 y las cuentas de los 18 casos) están en la web provisional (`m2_*.html`, sección `#m2`) y salen del mismo archivo con `--soluciones`: **nunca se copian aquí**. Ejemplos: **12 y 48 ranuras con 2, 4, 6 y 8 polos en los tres tipos**, una fila de botones por número de ranuras. Los que no se pueden (12 con 6 y 8 polos; 12 con 4 polos en una capa; 48 con 6 polos, Kpq = 2,67) lo dicen en un solo paso «No se puede hacer», con el estator y las franjas de las fases (el dibujo de `dev_calculos.html`, que por eso va también en las otras tres). En las cuentas, 12, 18, 30 y 48 ranuras.
- Orden de los pasos (el de la tabla de pasos del formulario): en los imbricados, primero los grupos impares (los de la tabla), cerrados con sus saltos; después los pares (en una capa, desde la ranura siguiente a la que llega el primer haz; en doble capa, en esa misma) y se cierran; luego «principio largo, final corto» y las uniones. En el concéntrico, primero los lados del grupo (U lados, m ranuras libres y otros U), sin cerrar; después se cierran las bobinas, luego los otros grupos y los saltos. **Las uniones, siguiendo la corriente y un paso para cada cosa**: desde U1 por el grupo 1 hasta su F; «¿por polos o por polos consecuentes?» y la unión al F o al P del grupo 2; la corriente por el grupo 2; la unión al 3… Lo que queda libre al final es U2.
- **T4.18 2D y T4.18 3D** (lo pidió el profesor): las dos del 4.18 llevan esa etiqueta en la tira, en la miga y en la tarjeta (campo `e` de `ANIM`, que `etq()` usa si está).
- **`dev_montaje.html`** (T4.18 2D, la quinta de la tira) no sale de `T4_animaciones.py`: se genera con `gen_montaje.py` y `montaje.js` (proyecto «Materiales para instituto», `maquinas/montaje_estator/`), que copian el estilo, la barra y el guion final de `dev_imb1_bobinas.html`; después, `tira_tema.py`. Parte 1, el material (chapa, papel aislante, cuña, separador de fases, hilo esmaltado, macarrón y cordón); parte 2, el montaje con dos ejemplos de imbricado de una capa: 12 ranuras y 2 polos (uniones soldadas) y **24 ranuras y 4 polos sin soldaduras, que es el D2 de la práctica (lo pidió el profesor)**: la fase entera del tirón en el molde, con los puentes entre grupos medidos antes con un cordel en el estator, y los grupos 2 y 4 dados la vuelta. En la plantilla, la franja de las ranuras es estrecha y los puentes van bien separados (lo pidió el profesor: «lo importante en este paso» es su cruce). Datos del taller (lo dijo el profesor): bobinas de 50 vueltas, ranuras numeradas a lápiz en la chapa (una de cada 3: 1, 4, 7, 10…), cuñas también de papel aislante (mismo color que el papel) y, al final, etiquetas U1…W2 con cinta de carrocero.
- **`dev_sentido.html`** (T4.19, lo pidió el profesor) tampoco sale de `T4_animaciones.py`: `gen_sentido.py` y `sentido.js` (proyecto «Materiales para instituto», `maquinas/sentido_bobinas/`, con su `LEEME.md`), que copian estilo, barra y guion final de `dev_montaje.html`; después, `tira_tema.py`. Sistema del taller que enseña: la bobinadora gira siempre hacia el mismo lado (las 4 bobinas de cada fase y las 3 fases), se marca **el principio** con cinta de carrocero, cinta aislante en cada bobina hasta meterla en la ranura, en la mesa **extremos hacia abajo, principio a la izquierda y final a la derecha**, y se meten siempre desde el lado de la caja de bornes.
- Mismos criterios que los dibujos del tema: U rojo, V azul, W verde; cabezas arriba; saltos, uniones y cables abajo; doble capa continua arriba y discontinua abajo; cables a la caja siempre en vertical; flechas solo en U; S grises en los polos consecuentes.

### Las del Tema 5 de 5.1 y 5.9
- Se editan directamente (cada `.html` lleva todo dentro; la cabecera de estilos es la de `curva_par.html`). Si cambia la tira, se pasa `tira_tema.py`.
- `motor_generador.html` tiene dos dibujos: uno ancho y otro estrecho para el móvil (menos de 560 px).
- `averias_motor.html`: motor de 5,5 kW, Δ 400 V 11 A / Y 690 V 6,4 A, red de 400 V (va en triángulo), bobinas de 1,8 Ω, aislamiento bueno «> 999 MΩ» (como en `aislamiento.html`). Las 8 averías: falta una fase (fusible fundido), derivación a masa (salta el diferencial), sobrecarga, térmico mal regulado (ruleta a 8 A), espiras en cortocircuito (1,4 Ω), dos fases cambiadas, estrella en vez de triángulo y rodamientos gastados. Para medir en Ω o con el megóhmetro hay que quitar antes la tensión (consignar) y las chapas y los cables. Con la fase que falta y el contactor cerrado, ese borne marca unos 200 V con las otras (le llega por las bobinas); con el contactor abierto, 0 V.
- Los apuntes del Tema 5 (12 páginas) llevan nueve recuadros «MÍRALO EN MARCHA» con QR, tres de ellos sobre las curvas del motor. El **5.10 Ampliación: los motores del coche eléctrico** va sin animación ni QR. En los apuntes de los temas 5 y 6 se escribe «rotor» y «estátor»; se mantienen las grafías de las animaciones anteriores (lo pidió el profesor).

### Tema 6
El QR de conexionado abre `variador_conexionado.html`. El dibujo se genera con `conexionado_fuente.py` y `cambios_R03.py` en la carpeta privada del tema. Los interruptores se manejan como en `variador.html`: con los dos cerrados o los dos abiertos se da la orden de parada. El piloto de fallo tiene alimentación independiente.

## Valores fijos (se repiten en las páginas: respetarlos en las nuevas)
Entre paréntesis, en cuántos `.html` de la raíz aparecen (hay 45; 42 sin contar las tres `dev_*_uniones`, que solo redirigen).
- **Paleta** (`:root`, 42): `--bg #EEF1F4`, `--ink #1a1a1a`, `--muted #56606b`, `--line #cfd6de`, `--card #fff`, `--acc #1F4E79`; oscuro `--bg #15191e`, `--card #1f252c`, `--ink #eef1f4`, `--muted #a9b3bd`, `--line #36404b`, `--acc #8EC1F0` (los mismos que Automatismos, con `--card` en vez de `--panel`). Portada: `--fase #D0191C`, `--neutro #1F5FBF` y los verdes `#5E8C1A`, `#6A9A1F`, `#9CCB4A`, como en Automatismos.
- **Colores de lo que se dibuja** (35-37): corriente `--cur #D9362E` (rojo), campo `--field #2E75B6` (azul), fuerza `--force #3F8F2A` (verde) —los de la mano izquierda—, cobre `--cu #C87533`, visto `--tok #2E8B3E`. Fases (23): `--ph1 #D9362E` (U), `--ph2 #2E75B6` (V), `--ph3 #3F8F2A` (W). Bien / mal (25-28): `--ok #3F8F2A`, `--warn #C00000` (oscuro `#7BC45A`, `#FF7B72`). Hierro (23): `--steel #9aa5b1`, `--steel2 #c3cbd3`.
- **Letra** (41): `"Atkinson Hyperlegible",Verdana,Arial,sans-serif`.
- **Cortes de ancho**: página de 1180 px (38) y 860 px (40); móvil a 620 px (38, donde se esconden las migas); 560 px para los dibujos estrechos (12).
- **Cajones**: el que cambia se llama «Qué pasa» en las hechas a mano (18) y «Qué está pasando» en las generadas (10); `id="exp"` (33); `class="boxes"` (12).
- **Tests** (los 4): cada pregunta `{n, tema, t, dif, tipo, q, ok, d, j, img, cap, o}` —`o`, el orden de las respuestas en papel (en Automatismos y Domótica es `ans`)—; `test_intermedio_2` lleva además `pl`. `dif` `M` o `D`; `tipo` `CON`, `APL`, `QPS`, `UNI`. Title de volver: «Volver al índice (Esc)». Textos fijos, `IMGS`, funciones `show`/`paint`/`answer`/`result` y corte de 1240 px, como en Automatismos.

## Comprobaciones automáticas
- **Antes de publicar**, `comprobar_web.py` (proyecto «Materiales para instituto», `claude/herramientas/`; skill «comprobar-web-de-clase») abre todas las páginas con Chrome en escritorio y en 400 px, en claro y en oscuro. **Errores**: fallos de JavaScript, enlaces rotos (también los que crea la portada), páginas que se salen por la derecha, la tira mal, un archivo que ya no está. **Avisos**: falta el botón de volver, la miga, el modo claro/oscuro o Esc. Con `--antes-git origin/main` dice qué páginas se ven distintas de las publicadas: tienen que ser solo las tocadas.
- **Al subir**, `.github/workflows/enlaces.yml` (lychee) revisa los enlaces de los `.html` de la raíz; un enlace a un archivo que no existe deja ✗ roja en el commit y manda un correo (la web se publica igual). Un PDF enlazado que aún no está subido va en `.lycheeignore` (una línea) hasta que se suba.
- **Cada noche**, el repositorio privado `BernardoTorio/comprobaciones` comprueba las tres webs y abre una incidencia si hay errores o páginas que han cambiado de aspecto.

## Los Word originales: `P:\instituto\originales`
Los PDF salen de un Word, que no se sube a GitHub pero **no se pierde**: está en `P:\instituto\originales` (NAS del profesor, fuera de git), común a las tres webs: `automatismos\ domotica\ maquinas\` › `temas\ practicas\ ejercicios\ tests\ examenes\ programacion\ otros\`, con la última versión arriba y todas en `versiones\nombre__AAAA-MM-DD_HHMM.docx`; además `_sin_clasificar\`, `_registro\` (índice, log, `pdf_sin_word.txt`), `reglas.csv` y `LEEME.txt`. Reglas de nombres, en `P:\instituto\originales\CLAUDE.md`.
- **El Word se llama igual que su PDF** (`temas\T1_T3_Electromagnetismo_Transformadores_Maquinas.docx` → `temas/T1_T3_Electromagnetismo_Transformadores_Maquinas.pdf`) y lleva la asignatura en el nombre (`…_Automatismos`, `2MT-…`, `…_Maquinas_2MB`); si no, una línea en `reglas.csv`.
- **Para cambiar un PDF publicado se parte de su Word** (la última o una de `versiones\`). Nunca se rehace desde el PDF sin mirar antes ahí; si no está (`_registro\pdf_sin_word.txt`), se avisa al profesor.
- **Todo Word nuevo o cambiado se guarda en su sitio** en cuanto está hecho; antes de escribir encima de la última, si no está ya en `versiones\` con su fecha, se copia allí. Sin acceso a la carpeta, se pide; si no se puede, se deja en esta carpeta o en «Claude outputs».
- La tarea de Windows «Archivo de Word de clase» (23:00 o al encender) guarda en `versiones\` los Word nuevos o cambiados de las tres webs, de «Claude outputs» y de Descargas, y pone arriba la última; no mueve ni borra nada. Para que pase ya: `P:\instituto\originales\archivar_ahora.bat`.

## Cómo se publica
1. Doble clic en `subir.bat`: descomprime el `maquinas*.zip` más reciente si lo hay (aquí o en Descargas), ordena los PDF en `temas/` y `practicas/`, hace `git pull --rebase --autostash origin main` (para traer lo publicado desde otro sitio; si da un conflicto, el .bat se para y hay que resolverlo a mano), `git add -A`, commit con fecha y `push`, y abre la web. Recargar con **Ctrl+F5** si se ve la versión vieja.
2. Si se trabaja con Claude: él mismo hace el commit y el push, uno claro por bloque, a `main`, probado antes en escritorio y en móvil (400 px), en claro y en oscuro, y revisado después en la web publicada. **Nunca subir zips ni .docx.**
3. Es una web de clase: los cambios de forma se hacen sin más; si un cambio toca lo que se explica o el texto de una pregunta, se pregunta antes.

## Mantenimiento de este archivo
`CLAUDE.md` es **la única fuente de reglas**; `AGENTS.md` (lo carga Antigravity) solo apunta aquí. Se escribe en presente **lo que vale hoy**; cómo se llegó a ello queda en `git log`.

**«cierre web»** (al acabar una sesión en la que se ha tocado algo):
1. `git status`: nada sin subir; ni `.zip`, ni `.docx`, ni copias sueltas (`*-1.html`, PDF que no enlaza nadie). Si hay alguna, se pregunta qué hacer.
2. ¿Decisión nueva del profesor, archivo, animación o test nuevo, o regla que cambia? Se escribe **en su sección**, en presente, **sustituyendo** lo que contradiga, sin fechas. Si va contra la norma o contra lo de siempre, «(lo pidió el profesor)», para que nadie lo «corrija». Si afecta a las tres webs, en las tres.
3. Word nuevos o cambiados, guardados en `P:\instituto\originales`.
4. `comprobar_web.py` sin errores; `AGENTS.md` sigue siendo solo el puntero.
5. Si `CLAUDE.md` pasa de **64 KB** (`wc -c CLAUDE.md`), se avisa: toca «compacta los md».
6. Commit (`CLAUDE.md: …` si solo cambian reglas) y push.

*Si lo hace Antigravity u otro agente:* `comprobar_web.py` no está en el PC (está en el proyecto «Materiales para instituto» de claude.ai, `claude/herramientas/`, y en el repositorio privado `BernardoTorio/comprobaciones`); si no lo tienes, prueba a mano las páginas tocadas (escritorio y 400 px, claro y oscuro: volver, Esc, tira, enlaces) y **avisa de que no se ha pasado**. Si solo tienes abierto este repositorio, **avisa de lo que haya que replicar en las otras webs** (automatismos, domotica, maquinas, RecuperacionAutomatismos, provisional).

**«compacta los md»** (cuando pase de 64 KB o una vez por trimestre):
- **Se quita**: fechas y «desde el…»; cómo era antes; commits de versiones viejas; lo dicho en dos sitios (se deja en el más lógico); detalles que se leen en el código; notas de cosas ya hechas o revisadas.
- **No se toca**: QR y nombres de archivo y de pestañas; criterios de dibujo; material del aula y letras; reglas de cableado, animaciones y tests; redacción y modelo de clase obligatorios; los «(lo pidió el profesor)»; Word originales y cómo se publica.
- Commit aparte que solo toque `CLAUDE.md` («CLAUDE.md: compactado»), con lo quitado resumido en el mensaje (se recupera con `git log -p CLAUDE.md`). Las secciones comunes a las tres webs, igual en las tres.
