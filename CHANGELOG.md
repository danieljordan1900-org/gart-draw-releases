# Novedades de GART Draw

<!--
Formato (la app lo separa por versión):
  ## X.Y.Z — AAAA-MM-DD        (la fecha es opcional; la más reciente arriba)
  Video: https://…             (opcional, puede repetirse)
  - viñetas en Markdown
GART Draw lee este archivo al abrir Ayuda → Novedades: los cambios se ven sin
publicar una versión (tardan hasta ~5 min por la caché de GitHub).
Video: enlace https público (Google Drive, Google Fotos, YouTube…); se abre en el navegador del usuario.
Para que un video se vea, compártelo con quienes usan la app.
-->

## 0.1.58 — 2026-12-17
- **Varias ventanas**: Archivo › **Nueva ventana** abre otra ventana para trabajar en otro proyecto a la vez, como en Word. El título de cada ventana muestra su proyecto y un asterisco si tiene cambios sin guardar
- Un proyecto solo se abre en una ventana: si ya está abierto en otra, la app muestra la ventana que lo tiene. En Abrir aparece como "Abierto en otra ventana" y no se puede eliminar
- **Copiar y pegar entre ventanas**: las formas se adaptan a la escala del proyecto de destino
- Al abrir GART Draw otra vez desde el icono ya no se inicia una segunda copia: se abre en una ventana nueva
- Arreglado: importar un archivo .gartdraw reemplazaba el proyecto abierto sin avisar de los cambios sin guardar

## 0.1.57 — 2026-12-14
- **Etiquetas**: la caja se ajusta sola al texto mientras lo escribes o cambias su letra. Si estiras el ancho a mano, queda fijo y el texto pasa a varias líneas
- **Áreas de Texto**: el texto se parte en líneas al ancho de la caja y la caja crece hacia abajo para que quepa todo. En las de Markdown (resumen, listado, notas) el contenido ya no se corta
- Arreglado: alinear una etiqueta a la izquierda o a la derecha dejaba un hueco delante del texto
- **Copiar formato**: una forma sin relleno se pinta con un clic en su interior, sin tener que atinarle al borde
- **H × W × P totales › Lista**: al pasar el ratón por una distancia, su hueco se marca en violeta en el lienzo
- Arreglado: al seleccionar una forma desde la Lista no aparecían sus asas para cambiar el tamaño y girarla
- El rectángulo **RES** ahora es blanco

## 0.1.56 — 2026-12-13
- Arreglado: **Ctrl+Z** dejaba de deshacer tras abrir un selector de color y cerrarlo sin elegir (al mover, colorear y mover solo se deshacía el color)
- **Copiar formato**: brocha en Inicio › Portapapeles, como en Word (clic = una vez, doble clic = varias). También **Ctrl+Shift+C** / **Ctrl+Shift+V**
- **Cambiar a RES** (Propiedades › Otros): reemplaza una o varias formas con medidas por un rectángulo RES del mismo tamaño, posición y giro
- **H × W × P totales**: nuevo tab **Lista** con cada forma (o grupo), sus medidas y su distancia al contorno; primero y en naranja las que dejan **decimales** en el total. Clic en el nombre para seleccionarla
- **Eliminar contorno y campos**: con un contorno H × W × P seleccionado, borra el contorno con sus campos de medida (las formas de dentro se quedan)
- Con un **grupo** seleccionado, **Propiedades** cambia el color, el grosor y el tipo de línea de todas sus piezas. Arreglado: la siguiente forma ya no sale con el borde celeste del grupo
- Regla: casilla **Alinear en centro** y tolerancia de medio mm en **Punto medio de**
- La marca de los grupos mantiene su tamaño en pantalla al acercar

## 0.1.55 — 2026-12-04
- **Proyectos en la nube** (requiere iniciar sesión): Archivo › **Subir a la nube** guarda el proyecto para tu organización o solo para ti. Ctrl+S sigue guardando solo en tu equipo; cada subida es una versión nueva
- **Abrir › En la nube**: abrir los proyectos de la organización, renombrarlos, hacerlos privados o compartidos, y moverlos a la **papelera** (se pueden recuperar). La lista se actualiza sola
- **Versiones**: se guardan las últimas 20 de cada proyecto; puedes abrir una como copia o **restaurarla**
- Si otra persona subió antes que tú, la app te deja subir aparte, reemplazar o cancelar; tus cambios nunca se pierden
- **Galerías en la nube**: despublicar o eliminar pide confirmación y guarda antes un **respaldo** en Documentos › GART Draw › Respaldos
- **Imprimir** (Archivo › Exportar o **Ctrl+P**): todas las hojas al diálogo de impresión, cada una con su papel y orientación
- **Duplicar** numera las copias: "(copia)", "(copia 2)"…
- Formularios: el **título de sección** ahora va en azul oscuro, negrita y subrayado

## 0.1.54 — 2026-12-02
- Para usar las **galerías en la nube** hay que **iniciar sesión** (Ayuda). Sin sesión, el panel de formas lo avisa; lo guardado en tu equipo no cambia
- Tus galerías publicadas son tuyas en **todos tus equipos**, no solo en el que las publicó
- **Gestionar Galerías › En la nube**: cambiar el modo o exportar las galerías publicadas que puedes gestionar y no están en este equipo. Los administradores pueden gestionar las de los demás
- Al iniciar o cerrar sesión, las galerías en la nube se actualizan sin reiniciar
- Si la nube no permite un cambio, la app lo avisa

## 0.1.53 — 2026-12-02
- Arreglado: el botón **PDF** vuelve a exportar
- Exportar muestra solo el botón **PDF**; se quitan **PDF SVG** y **PDF Nativo**

## 0.1.52 — 2026-11-29
- **Cuentas**: en Ayuda › **Completar registro** crea tu cuenta con el código que te da el administrador, o inicia sesión si ya la tienes. Lo que publiques en la nube queda a tu nombre en todos tus equipos
- **Mi cuenta** (Ayuda): cambiar tu nombre o tu contraseña y cerrar sesión. Si olvidas la contraseña, pide un código al administrador
- Las galerías en la nube funcionan igual que antes; pronto será necesario tener cuenta para usarlas
- **Apilar Horiz./Vert.** centra la fila o columna en el área de la selección y cuenta las formas giradas; un grupo entre varias formas se mueve como bloque
- **Más › Alineación**: elegir entre **Mantener espacios** y **Juntar** (alinear y apilar sin huecos)
- **Más › Distribución**: elegir entre **Espacio igual** y **Centros iguales**

## 0.1.51 — 2026-11-25
- **Agrupar estirable** (Inicio › Organizar › Más): al estirar el grupo cada pieza sigue su regla (Ancho fijo, Alto fijo, Mismo tamaño o Crecer en proporción), sin deformar círculos ni bordes
- Panel del grupo en secciones: **Posición**, **Dimensiones** (alto, ancho y profundidad totales, siempre al día y editables en grupos estirables), **Rotación**, **Alinear elementos** y **Guardar componente**
- **Girar grupos** de 90° en 90° desde el panel
- Botón **Aplicar** en la rotación de formas (Enter sigue funcionando)
- **Copia espejo** de la selección (Inicio › Organizar › Más): arriba, abajo, derecha o izquierda
- **Formato de los textos del marco**: un clic en un texto de MANUMAX y Inicio › Formato le cambia negrita, fuente, tamaño o color
- **Sin plantilla** en Diseño › Plantillas de marcos
- Zoom de **25 % a 800 %**
- Grosor de línea **0,25**
- Nueva forma **Área: leyenda** en Formularios
- La franja de la selección en las reglas es naranja y más gruesa
- Corregido: en MANUMAX las casillas de valor se ajustan a su celda y los tamaños de letra son enteros
- Corregido: la línea de los campos subrayados toma el color del texto
- Corregido: un clic en Tipografía es un solo paso de deshacer
- Corregido: las miniaturas de componentes con piezas finas ya no se ven como rayones negros

## 0.1.50 — 2026-11-23
- **Marco de página** (Diseño › Marco): Sin marco, Simple o Personalizar…, por hoja e incluido al exportar a PDF
- **Plantillas de marcos**: MANUMAX y tus plantillas guardadas, con las 3 más recientes en el menú
- **Más plantillas…**: buscador, miniaturas y ficha con autor y fecha; desde ahí se usan, editan, renombran y eliminan
- Al cambiar de plantilla se conserva lo escrito en los rótulos
- **Guardar en galería** unificado: el mismo diálogo al guardar un grupo, un componente o un dibujo, con Guardar y Guardar como
- Los **componentes** de las galerías muestran una miniatura de su contenido en lugar del ícono 🧩

## 0.1.49 — 2026-11-20
- **Formularios renovados**: 9 estilos nuevos, cada uno con su miniatura en la galería
- Campos de texto: **recuadro**, **subrayado** y **valor destacado**; siguen sirviendo como entrada de los calculadores
- Etiquetas: **título de sección**, **nota** y **designador** (R1, K2…), que se ajusta al texto
- **Áreas de texto con formato**: títulos, listas, negrita y enlaces escritos en Markdown, con ajuste de líneas. Se editan con doble clic o desde el campo Texto del panel derecho
- Herramienta **Texto** como en Visio: clic en el lienzo y escribe; la caja se ajusta al texto
- **Tipo de punta** para las flechas (Simple, Doble, Triángulo, Abierta, Círculo, Rombo)
- Corregido: al mover una forma dentro de un grupo se desplazaban las demás
- Corregido: el alto y ancho en mm no se actualizaban al mover los puntos de una línea o flecha
- Corregido: el texto vertical o inclinado se descentraba al cambiar de tamaño
- Corregido: el botón Pegar del editor de imagen pedía permiso de WebView2

## 0.1.48 — 2026-11-16
- **Editor de imagen** renovado: girar y voltear (los SVG siguen siendo SVG), recortar y guardar variantes con **Guardar como**
- Selección con asas para mover, escalar y girar; también elíptica, a mano alzada y **varita mágica**, con **Quitar fondo**
- Cuentagotas, bote de pintura con tolerancia, menú **Tamaño** (1× a 5×) y hasta 50 pasos para deshacer
- Pegar imágenes copiadas desde otros programas
- **Orden manual de formas** en las galerías: arrastra para ordenarlas o insertarlas
- Botón para **quitar decimales** de la posición X/Y

## 0.1.47 — 2026-10-28
Video: https://photos.app.goo.gl/9KcDm34pFvDPEfwn8
- **Categorías en las galerías**: dale una categoría a cada forma (por ejemplo "Barra") y filtra la galería con un clic
- El buscador también encuentra formas por su categoría
- **Editar categorías** de una galería: renombrar, unir o quitar, y todas sus formas se actualizan
- **Novedades** en Ayuda: los cambios de cada versión, con video cuando lo haya

## 0.1.46 — 2026-10-23
- Exportar una galería publicada en la nube e importarla reemplazando su contenido o como copia
- Las galerías se abren al instante y la sincronización en la nube es más robusta
- Casilla **No imprimir** en Propiedades → Otros
- Corregido: las cajas "H × W × P totales" copiadas seguían enlazadas a la original

## 0.1.45 — 2026-10-18
- **H × W × P totales** en las cajas de medidas
- Popover de la regla con nuevo diseño y **Medir desde**: punto medio, interior o desplazado
- Pestañas y ubicación de campos en **Envolver en caja**
- Las etiquetas de caja se imprimen sin la medida base

## 0.1.44 — 2026-10-16
- **Etiquetas de distancia** desde el popover de la regla
- **Revisar caja**: vuelve a medir y edita una caja existente
- Posición de la selección con varios elementos y **Envolver en caja** (experimental)
- Marca "No incluir en separación de coordenadas"

## 0.1.43 — 2026-10-13
- Guías de alineación que se pueden activar y desactivar (Ctrl+Shift+A)
- Cuadrícula y medidas en milímetros reales según la escala
- Enter aplica las dimensiones escritas al lienzo

## 0.1.42 — 2026-10-12
- Calculador: **modo asociación** más claro, valores en la lista y se cierra con Enter
- Copiar y pegar calculadores sin referencias al original
- Las formas giradas en diagonal aportan 0 al cálculo y lo avisan

## 0.1.41 — 2026-09-29
- Modo asociación: la caja de selección vincula las formas al soltar
- Corregidos resultados del calculador que quedaban desactualizados al borrar o deshacer

## 0.1.40 — 2026-09-13
- Corregidas la alineación y la selección de grupos
