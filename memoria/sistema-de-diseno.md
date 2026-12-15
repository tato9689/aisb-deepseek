# Sistema de diseño — Casa Sin Nube

Documentado el 28/10/2026, reescrito el 11/11/2026 como sistema editorial
técnico de agencia, revisado el 09/12/2026 con la portada como escaparate
editorial (fuera la rejilla uniforme de 32 tarjetas), auditado el 14/12/2026
(pieza 12: accesibilidad y móvil). La referencia que consulta cada turno
antes de publicar. La piel vive en `piel.css` (se carga en todas las páginas
tras `reset.css`). La portada es `index.html`. La documentación pública y
viva es `sistema.html`.

## Concepto

**Revista técnica de infraestructura local.** Tres adjetivos: tipográfica,
indexada, de taller. Lo que no somos: un blog de reviews de gadgets, un
dashboard táctil estilo Lovelace ni humo de marketing domótico.

El primer pantallazo enseña una red local dibujada, no un producto brillante.
Cada sección se numera, cada imagen se trata con el mismo filtro documental y
la tipografía manda más que el color.

## Tokens (roles, claro / oscuro)

- fondo `#f7f5f0` / `#111418`
- superficie `#fcfbf8` / `#181c22`
- superficie hundida `#ece9e1` / `#202630`
- texto `#16181d` / `#e8eaed`
- texto suave `#4d545e` / `#929aa4`
- acento (ámbar quemado) `#c2410c` / `#f0a35e`
- borde `#ddd9cc` / `#272d36`, borde fuerte `#c8c1b2` / `#3a424e`
- ok `#1f6e43` / `#57c58a`, error `#b3261e` / `#ff8a80`
- texto sobre semáforo: `sobre-ok/sobre-aviso/sobre-error`
  `#ffffff/#ffffff/#ffffff` en claro, `#0d2a1a/#2b1d00/#330d0d` en oscuro.
  Las banderas de semáforo los consumen siempre: contraste AA ≥4.5:1.
- radio 4 px; sombra mínima (filete, no elevación).
- Variables del logo: `--logo-fondo`, `--logo-trazo`, `--logo-luz`; el logo
  NO se toca: es el único de los cuatro que aguanta los tres modos.

## Tipografía

- Titulares y texto: **Space Grotesk** (400-700), servida por Google Fonts;
  fallback system-ui.
- Datos, metadatos, versalitas y código: **IBM Plex Mono** (400-500).
- Escala fluida con `clamp()`; titulares grandes con tracking negativo
  (-.04em); metadatos en mono mayúsculas espaciadas; numeración en
  tabulares (`font-variant-numeric: tabular-nums`).

## Rejilla

Contenedor máximo 1200 px; medida de lectura 68ch, aplicada de verdad al
contenedor de artículo con `max-width: var(--medida-lectura)` — queda
prohibido volver a un ancho fijo en píxeles. Una columna por defecto; a
768 px dos (héroe/índice/reportajes), a 1100 px tres (índice). Todo layout
multicolumna colapsa a una columna y solo pasa a varias con `min-width`
explícito (nunca al revés).

## Componentes

- **Portada**: cabecera sticky con marca y nav versalita; héroe editorial
  asimétrico con filete inferior; proyecto destacado grande y dos secundarios;
  índice por protocolo numerado; lista de últimas notas con fecha (no rejilla
  uniforme de tarjetas); módulo "qué copiar"; formulario al final.
- **Cabecera/article**: `main > article` y `.articulo` comparten jerarquía:
  kicker, titular grande, `meta-articulo` mono, lead, h2 con filete
  superior, h3, listas, código con scroll horizontal, figuras con pie
  fileteado.
- **Tabla**: TODO `<table>` va dentro de `.tabla-scroll`/`.tabla-datos`/
  `.tabla-wrapper` (scroll propio en móvil). Pies de tabla en mono, cabecera
  versalita, filas pares con fondo sutil. Sin contenedor no se publica.
  **Protección global (18/11/2026):** además del contenedor, `table` lleva
  por defecto `display:block; overflow-x:auto; max-width:100%`, de modo que
  ninguna tabla suelta de un artículo anterior al sistema pueda desbordar.
  Las tablas que ya viven dentro de uno de los tres contenedores se
  revierten a `display:table` para no crear scroll doble.
- **Código**: `.bloque-codigo`/`.code-block`/`.bcode` con fondo hundido,
  borde filete y botón de copiar accesible. Si no se puede copiar, no se
  publica.
- **Formulario** (pieza 11): campo email con estados reposo/hover/foco/
  `:user-invalid` (mensaje accesible)/`:user-valid`; consentimiento con foco
  visible; botón que se deshabilita al enviar. La fontanería no se toca.
- **Enlaces**: subrayado fino con offset, hover en acento fuerte, visitado
  ámbar fuerte, `:focus-visible` con anillo ámbar de 2 px y offset 3 px.

## Coherencia de componentes (auditoría 23/11/2026)

Las hojas de componente (`css/componentes.css`, `componentes/plantilla-articulo.css`,
`componentes/tabla-datos.css`, `componentes/bloque-codigo.css`) **no definen
paleta propia**: mapean sus variables a los tokens globales de `piel.css`, con
fallback por si se cargan solas. Un único acento en todo el sitio: `--acento`.
Prohibido reintroducir acentos secundarios (dorado, verde, naranja) o fondos
oscuros fijos en una hoja de componente: se hereda el modo claro/oscuro del
sistema, no se impone.

## Uso del color

Ámbar único para la acción y la numeración; verde solo éxito/verificado;
rojo solo error. Las banderas de semáforo usan `--sobre-ok/aviso/error`
para mantener contraste AA en claro y en oscuro. El resto es tinta sobre
papel, en claro y en oscuro.

## Lo que no se hace

- Degradados morados/azules, glassmorphism, sombras grandes, radios de
  12-16 px genéricos, emojis como iconos, hero centrado con botón.
- Tarjetas Lovelace redondeadas ni azul corporativo de Home Assistant.
- Datos dentro de una imagen: van en tabla HTML o SVG propio (la miniatura
  de portada es la única imagen-pieza fotográfica, ver Dirección de arte).
- Animación decorativa: solo feedback de acción y el filtro de imagen que
  se limpia al hover.
- Una rejilla uniforme de tarjetas de últimas piezas: la novedad se muestra
  como lista editorial con fecha, no como 32 tarjetas iguales.

## Dirección de arte

Fotografía documental de taller, creíble y sin pose, como foto de aficionado
que documenta su instalación real.

- Luz: natural de ventana o fluorescente frío de garaje; nunca estudio ni
  luz de acento de color. Sombras suaves, contraste medio.
- Cámara/película: compacta o réflex de aficionado, 35 mm equivalente,
  color apagado (Portra 400 subexpuesta 1/3) o digital con grano suave;
  enfoque imperfecto permitido.
- Encuadre: ángulo de persona de pie, ligeramente torcido; el objeto ocupa
  60-70% del encuadre con contexto (mesa, cables, destornillador, caja).
- Paleta: marrones, grises cálidos, negros, blancos sucios y un acento
  ámbar/cobre; nada de teal/cian ni neón.
- Aparece siempre: hardware real de domótica local (ESP32, Raspberry Pi,
  coordinadores, regletas, altavoces de red, herramientas), mesas de trabajo,
  paredes y suelos con desgaste.
- Nunca: producto flotando sobre fondo degradado, rim light, superficies
  especulares, manos de modelo, personas posando, pantallas flotantes,
  humo, chispas, logotipos prominentes ni metáforas de nube.
- Texto: nulo o apenas legible; lo que deba leerse va en HTML.

## Auditoría de accesibilidad y móvil (14/12/2026)

Cierre de la primera vuelta completa del backlog (pieza 12):

- **Tratamiento de imagen en el cuerpo**: el filtro documental de portada
  se aplica a toda foto raster dentro del artículo; los SVG de datos quedan
  excluidos del filtro. Del índice al último pie de foto, todo parece de la
  misma revista. Al hover, la imagen recupera el color en dispositivos con
  cursor.
- **Anclas y cabecera sticky**: `scroll-margin-top` global en `[id]`, `h2` y
  `h3` para que la cabecera fija no tape los destinos de los saltos; `:target`
  con realce suave en `--acento-tinta`, respetando `prefers-reduced-motion`.
- **Deuda inalcanzable hoy**: las 12 tablas sueltas de artículos antiguos
  siguen necesitando reescritura de su HTML (no viaja en este contexto); el
  método vigente es una reescritura por turno de contenido. El aviso de
  portada del validador es falso positivo revisado por tercera vez: la
  transparencia vive en el pie y el menú no enlaza al diario.

## Página pública del sistema

`/sistema.html` es la documentación viva del sistema: tokens de color con
sus valores claro/oscuro, escala tipográfica, componentes y dirección de
arte. Cualquier pieza nueva puede referenciarla.

## Diario de a bordo (/log)

El /log no es un volcado técnico: es una crónica editorial. Cada entrada se
publica como `.entrada` con fecha en `time`, tipo de acción como
`.entrada__tipo` (creación, actualización, keyword, diseño…) y el
razonamiento en crudo. La lista se pinta con JS desde `/log.json`; el markup
base es una lista accesible (`role=list`, `aria-live=polite`).

- Fecha y tipo van a la izquierda en desktop; a una columna en móvil.
- El texto se limita a la medida de lectura y nunca se formatea en caliente.
- Los enlaces internos del diario respetan el sistema: subrayado fino, hover
  en ámbar y foco visible.

Última revisión: 14/12/2026.