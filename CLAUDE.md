# Creador de Propuestas (Calculadora Megamedia 2026)

Responder siempre en español. Los mensajes de commit también van en español, en infinitivo
y describiendo el cambio (ej. "Parear por nombre, plataformas y alcance…").

## Proyecto

- `Creador de Propuestas.html`: toda la aplicación (HTML + CSS + JS en un solo archivo, sin build
  ni dependencias). Catálogo de formatos, calculadora de propuestas e importación de pautas Excel.
  Es la única copia: no hay archivos espejo que sincronizar.
- `api/propuestas.js`: función serverless de Vercel que lee/escribe el registro compartido de
  propuestas en Supabase (tabla `propuestas`, ver `supabase/propuestas.sql`).
- `assets/`: logos de plataformas.
- Los `.xlsx` y `(CSV)*.csv` de la raíz son pautas de ejemplo y no se versionan.

## Publicación

Vercel (proyecto `calculadora-megamedia-2026`) publica automáticamente desde GitHub con la raíz
del repo como Root Directory. `vercel.json` sirve `Creador de Propuestas.html` en `/` y
`.vercelignore` deja fuera los archivos de trabajo.

## Accesos

- `EJECUTIVOS` lista quién puede entrar; `EJEC_PERFILES` da cargo y, con `cats`, limita el catálogo a esas
  categorías (ej. Antonia Miranda, Ejecutiva Influencers: solo `influencers`). Con acceso limitado se ocultan los
  otros grupos, la búsqueda y "Crear OT WEB" (`.full-access-only`), y se desactivan
  los formatos de otras categorías (`limpiarFmtsNoPermitidos`).
- Reporte del equipo con acceso solo a Influencers (`reporteSoloInfluencers`): sus propuestas completas y, de las de otros,
  solo el ítem Influencers (`filtrarReporteInfluencers`). Cada registro del equipo guarda `infInv`, `nInfluencers` e
  `influencers` (`infResumenFromState`); los registros antiguos sin ese dato salen con inversión "s/d".

## Patrocinio (marca interna)

- Influencers: cada influencer tiene Nombre (`name`) y Usuario (`user`, @handle o URL). En Excel y PDF el usuario va en la
  columna REFERENCIA como hipervínculo al perfil según la plataforma (`infProfileUrl`; la primera si son varias).
  Propuestas antiguas con el @handle en `name` se leen como usuario (`infUserRaw`/`infNameOnly`).
- Formato por influencer (`formato`: Reel, Story, Post o Live, `INF_FORMATOS`), al lado de la plataforma; sale en la
  plataforma detalle con `infDisplayPlat` ("Instagram · Reel · Colaborativo con Mega").
- Descripción por influencer (`desc`, opcional): sale en TEMÁTICA / DESCRIPCIÓN de su fila (tabla, Excel, PDF). La
  descripción general del bloque es la del formato (`descCustom`) y sale en la fila TOTAL; al importar se recuperan las dos
  (`infDescGeneral`). La plantilla trae la columna DESCRIPCIÓN (opcional).
- Cada tarjeta de influencer tiene "Duplicar" (`duplicarInfluencer`): copia todos sus datos justo debajo para cambiar
  formato/plataforma o poner otro influencer.
- Cantidad por influencer (`qty`, a mano) es obligatoria: `validarObligatorios` no deja exportar sin ella y lleva al campo
  (`infq_<fmt>_<idx>`). Sale en la columna CANT. El alcance manual es por pieza (se multiplica por la cantidad);
  la inversión del influencer es total.
- Inversión por influencer (`precio`) y Fee de Gestión del bloque (`s.feeGestion`, `s.feeVisible`): el total de
  influencers = inversión + fee (`calcInfluencerTotals`). Fee visible → línea "Fee de Gestión" en Excel/PDF; no visible →
  sin línea, incluido en el total y, con detalle, repartido en proporción a la inversión de cada influencer.
- Al exportar Excel o PDF, `preguntarDetalleInfluencers` pregunta si va la inversión por influencer o solo métricas y
  "TOTAL INVERSIÓN INFLUENCERS" (`EXPORT_INF_DETALLE`). `expandInfExportRows` arma esas filas (sin sumar a los totales);
  la tabla de resultados de la app siempre muestra el detalle y el fee.
- Cada influencer tiene además "¿Colaborativo con Mega?" (`colab`, sale en la plataforma: "Instagram · Colaborativo con Mega"),
  solo en plataformas que permiten colaborativo (`INF_COLAB_PLATS`, hoy solo Instagram; en combinadas: "… en Instagram"),
  y "¿Patrocinado?" (`patrocinado` + `impPatro`).
- Impresiones del influencer = alcance por pieza × cantidad (la suma de los alcances de sus piezas) + patrocinadas
  (`infImpOrg`, `infImpTotal`).
- Seguidores de la cuenta (`seguidores`) es obligatorio (`validarObligatorios`, campo `infseg_<fmt>_<idx>`): es el universo
  del Sainsbury dentro de la cuenta.
- Alcance de Influencers (`infAlcCuenta`, `infAlcParts`): nivel 1 por cuenta (usuario/nombre + plataforma, `infCuentaKey`):
  una pieza por unidad con el alcance por pieza, cruzadas con `calcAlcCuenta` usando los seguidores como universo (descuenta
  la audiencia duplicada); lo patrocinado (impresiones ÷ 1,2) se cruza con el universo digital. Nivel 2 entre cuentas y con
  la campaña (`rowAlcParts`). Ej.: 10.000 × 2 piezas con 50.000 seguidores → 20.000 impresiones y 18.000 de alcance.
- El Excel lleva columnas ocultas P "REACH PIEZA" y Q "SEGUIDORES" para reimportar sin perder datos; sin REACH PIEZA,
  al importar alcance por pieza = impresiones ÷ cantidad y sin patrocinio. La plantilla de Influencers trae SEGUIDORES visible.
- Si a un formato RRSS se le suben las impresiones sobre la base (`isFmtImpModified`) o un influencer es patrocinado,
  `row.impModified` marca la fila: en la tabla de resultados (`td.patro`) y en el Excel (negrita + amarillo claro `PATRO_BG`)
  alcance/impresiones quedan destacados, sin texto explicativo (es interno, no para el cliente).

## Exportar Tarifario (PDF para clientes)

- Botón "Exportar Tarifario" (`exportarTarifario`, jsPDF; `.full-access-only`): PDF A4 horizontal con logo Megamedia Digital,
  portada, contenido y los formatos por sección (`TARIFARIO_SECCIONES`) con plataformas, call to action / temática (`desc`),
  presencia de marca, impresiones estimadas, ejemplo (`ref`, enlace) y valor unitario (precio fijo o CPM; radios con una columna por radio).
- Sale siempre del catálogo (`CATS`) y en CLP, nunca de `STATE`: sin descuentos, ediciones de la propuesta ni formatos
  personalizados (`customType`). Sin precio de catálogo (Producción, Influencers) sale "A cotizar".
- Lo ven clientes: los textos del catálogo (`desc`, `marca`, `ref`) no deben llevar notas internas ni de una campaña puntual.
- Un formato nuevo en una categoría existente aparece solo; una categoría nueva hay que sumarla a `TARIFARIO_SECCIONES`.
- No van en el tarifario, aunque siguen en la calculadora: Vodcast, Programas, Teleseries y Live Shopping.
- `oculto:true` en un formato (hoy "5 Tips", "5 Tips — Megadeportes" y "Cosas que Deberías Saber") lo saca de la lista, el buscador, la plantilla y el
  tarifario; se ve solo si una propuesta ya lo usa (`fmtVisible`), y el importador lo sigue reconociendo.
- El PDF va protegido (solo ver e imprimir).

## Pauta Excel e importación de formatos

### El Excel manda sobre el catálogo

Al importar una pauta o al crear/actualizar un formato a partir de un Excel, usar siempre
las **plataformas**, **alcances** e **impresiones** que vienen del Excel, no los del catálogo.

- Plataformas: las del Excel reemplazan a las del catálogo (altas y bajas), conservando el nombre tal como viene.
- Impresiones por plataforma: usar la columna de impresiones por fila (`IMPRESIONES`), no `IMPACTOS TOTALES`
  (es el total × cantidad y suele venir en celda mergeada solo en la primera fila).
- Cantidad: viene de `CANTIDAD`; las impresiones del formato son por unidad.
- Formatos Web/Display (`cat.id==='web'`): se calculan con `s.webPlats` (plataforma web + impresiones por línea),
  no con `s.pautaPlats`. Mapear las plataformas del Excel a `WEB_PLATAFORMAS` (ver `pautaWebPlatsFromEntry`).
- CPM de formatos web (y Display/Paid Media LS): inversión = impresiones × CPM ÷ 1.000. Si el Excel trae
  columna `CPM` (por fila o por plataforma) se usa ese CPM; si no trae CPM pero sí inversión (`VALOR BRUTO`,
  `INVERSIÓN`; o si no, `INV. NETA FINAL`), CPM = inversión × 1.000 ÷ (impresiones × cantidad)
  (`derivePautaCpmFromInv`); si no hay ninguno, el CPM por defecto del catálogo (`f.precio`).
  Sin impresiones en el Excel se usan las impresiones por defecto del formato.
- Al editar el CPM de un formato web (`applyCpmPrecio`) también se mantiene la inversión y cambian las impresiones; editar
  cantidad, impresiones o inversión sí cambia la inversión.
- Descuento unitario en formatos web por CPM (`applyCpmDto`): rebaja el CPM, no la inversión. La inversión se mantiene (`wp.invBase`)
  y suben las impresiones = inversión × 1.000 ÷ (CPM con dto. × cantidad). Bruto = impresiones nuevas × CPM tarifa. Con 100% el formato
  queda bonificado (inversión 0, impresiones a tarifa). Los web de precio fijo (ej. Skin) siguen con el descuento sobre el precio.
- Temática / descripción: la columna suele llamarse `CALL TO ACTION /TEMÁTICA A TRATAR` (también
  `TEMÁTICA` o `DESCRIPCIÓN`); `detectPautaHeaderMap` la reconoce por contener "temática" o "descripción".
  Al importar, esa temática reemplaza la descripción del formato elegido solo en esa propuesta
  (`s.descCustom` en `stampPautaEntryOnFmt`), sin tocar el catálogo.
- Referencia / ejemplo (`REFERENCIA`, `EJEMPLO/REFERENCIA`): se guarda por propuesta en `s.refCustom` (una por línea)
  aunque el formato sea del catálogo, y sale siempre en la tarjeta, el Excel (columna REFERENCIA, hipervínculo) y el PDF
  (`fmtRefs`). En radios, las filas de cada radio suman su ejemplo. Sin referencia en el Excel se usa `f.ref` del catálogo.
- El catálogo solo rellena lo que el Excel no trae (por ejemplo, repartir un total mergeado entre plataformas).

Ejemplo (fila "Corte react digital", cantidad 4, total 208.000):

```js
pautaPlats:[
  {plat:'Instagram Mega',alc:30000},
  {plat:'Facebook Mega',alc:10000},
  {plat:'Shorts Mega',alc:2000},
  {plat:'TikTok Mega',alc:10000}
] // imp: 52000 por unidad
```

### Influencers al importar

- Filas con MEDIO/ORIGEN "Influencers" (como salen en el Excel de la calculadora) no se parean con el catálogo:
  `isPautaInfluencerRow`/`addPautaInfluencerRow` las leen como influencers (nombre = TIPO DE CONTENIDO, usuario = REFERENCIA,
  CANT., PLATAFORMA DETALLE "Instagram · Reel · Colaborativo con Mega" → plataforma/formato/colaborativo, REACH PIEZA (oculta)
  = alcance por pieza, IMPRESIONES sobre alcance × 1,2 × cantidad = patrocinadas, VALOR BRUTO = inversión). "Fee de Gestión" da el fee y "TOTAL … INFLUENCERS" el total
  (si no hay inversión por influencer, queda como monto único). `applyPautaInfluencers` los suma al formato Influencers.
  Así, un Excel exportado con detalle se puede pegar en una pauta con otras plataformas e importarse junto.
- Plantilla manual de Influencers (`descargarPlantillaInfluencers`, tarjeta en "Descargar plantilla" junto a Mega y Radios):
  MEDIO "Influencers" | NOMBRE INFLUENCER | USUARIO | PLATAFORMA | FORMATO | COLABORATIVO CON MEGA | CANT. | ALCANCE POR PIEZA |
  IMPRESIONES PATROCINADAS | INVERSIÓN (CLP), con listas en `_listas` y una fila "Fee de Gestión". `detectPautaHeaderMap`
  reconoce esos encabezados (`refEsUsuario`, `colab`, `impPatro`, `infReach`, `formatoCol`); sin CANT. el influencer queda
  con cantidad vacía para que la validación la pida.
- Con acceso solo a Influencers (Antonia) se puede importar y bajar la plantilla de Influencers; al importar se omiten los
  demás formatos (`catPermitidaFmtsPauta`).

### Pareo de formatos

- El nombre del formato manda. Plataformas y alcance desempatan y, si no calzan, el pareo pide confirmación
  con las alternativas más cercanas (`pautaWeightedScore`, `pautaCandidateFirm`).
- Si falta o sobra una plataforma, la propuesta usa las del Excel (altas y bajas) sin crear un formato nuevo.
- El nombre visible de esa propuesta pasa a ser el del Excel (`nameOverride`). Un formato nuevo solo se crea
  si el nombre y la descripción no se parecen a ninguno del catálogo.
- Columnas que contienen "tipo" pero no son el formato (ej. `TIPO AUSPICIO`) no deben mapearse a `TIPO DE CONTENIDO`.
- Ids que empiezan con `vod_` se tratan como Vodcast y `prog_corte_` oculta el campo "Nombre del Programa".

### Sección React

- Todo formato cuyo nombre visible o id contiene "react" (`isReactRow`) va en secciones React propias,
  justo antes de Web, en la tabla de resultados, el Excel y el PDF, aunque tenga etapa o sea de Live Shopping.
- Una sección por programa ("React Detrás del Muro", `reactSectionsByProgram`): primero el React del programa
  y debajo sus derechos (corte react, auspicio, dinámica). El programa se compara sin mayúsculas ni tildes.
- Puede haber varios React por propuesta: al importar, el nombre del Excel separa instancias
  (`pautaInstanceKeyFromEntry`) y el programa se toma del nombre ("React VCTEx2" → "VCTEx2", `reactProgFromName`);
  a mano, con el botón "+ Agregar otro … para otro programa" (`agregarOtroReact`).
- La presencia de marca del Excel se guarda por formato en `s.marcaCustom` y se lee con `fmtMarca`.
- Todo React muestra el campo "Nombre del Programa" y es obligatorio: Excel y PDF no se generan si falta
  (`validarObligatorios`, que también exige el programa o bloque horario de DAI Tanda Programa).
  Al faltar un dato, `irACampoObligatorio` abre el formato, lleva al campo, lo marca en rojo y deja el cursor listo. Su Medio en Excel/PDF es "React [programa]" (ej. "React Detrás del Muro").

### RRSS Radios

- Orden de salida (tabla de resultados, Excel y PDF): primero todo Mega (etapas, sin etapa, React), luego una
  sección propia con los formatos de radio (`isRadioExportRow`, `partitionExportRows().radios`, aunque tengan etapa)
  y al final Web.
- Plan de medios del área editorial de Radios (hoja "PLAN DE MEDIOS", encabezado desde la columna B):
  `MARCA | CAMPAÑA` arriba dan cliente y campaña; columnas `RADIO` (= ORIGEN, celda combinada que se arrastra a las
  filas siguientes, `origenCarry`), `FORMATO` (= tipo de contenido, si no hay `TIPO DE CONTENIDO`), `TEMA A TRATAR`
  (= temática), `TOTAL DERECHOS` (= cantidad), `IMPRESIONES/ IMPACTOS`, `VALOR UNITARIO` y `VALOR NETO`. Referencia "NA" se ignora.
  Con `TOTAL DERECHOS` las impresiones de la fila son el total de las piezas y se dividen por la cantidad (`impEsTotal`).
  `VALOR UNITARIO` (`precioUnit`) es el precio por pieza y no cuenta como inversión; sin él, precio = valor de la fila ÷ cantidad
  (ej. 4 cápsulas × $1.000.000 = $4.000.000).
  El pareo por palabra clave de radio no pide confirmación aunque la plataforma no calce con el catálogo.
- El libro puede traer la plantilla vacía ("Pauta editorial") y la pauta llenada en otra hoja ("Propuesta Radio"):
  `parsePautaXLSX` usa la hoja visible con más formatos.
- Con ORIGEN de radio ("Digital Romántica") los nombres cortos se parean por palabra clave (`pautaRadioFmtIdFromName`):
  historia, posteo/carrusel, cápsula (vivencial → exterior), reel, tiktok, nota, enlace/simulcast (también "simulcat").
  Historia, Nota Web + RRSS, Reel y TikTok son un solo formato, lo produzca el cliente o la radio (`rad_*_radio`, tarifa más alta);
  los `rad_*_cliente` quedan ocultos para propuestas antiguas y al importar llevan al vigente (`unidoEn`, `fmtIdVigente`).
- `formato_id` solo se usa si el nombre del Excel se parece al formato (`pautaFmtIdTrusted`): al copiar filas suele quedar desfasado.
- Cada fila es una radio del formato (`applyPautaRadioEntry`): estación desde ORIGEN, impresiones de la fila y precio
  desde `VALOR`/inversión. Filas de otra radio con la misma temática y etapa se suman como otra radio del mismo formato.
- Igual que Mega, cada radio guarda sus plataformas con impresiones/impactos (`re.plats`, se ven con `radioEntryPlats`):
  las del Excel (una celda combinada reparte el total en partes iguales) o las del catálogo, escaladas a las impresiones
  de la radio. Redes y web llevan la radio en el nombre ("Instagram Romántica"), clave `instagram|romantica`.
- El alcance de radios usa el mismo Sainsbury en dos niveles que RRSS (`radioEntryAlcParts`), con los followers
  de cada cuenta de radio en `PLAT_UNIVERSO` (Instagram, TikTok y YouTube de cada radio).

### Alcance (Sainsbury en dos niveles)

- Alcance por salida = impresiones ÷ frecuencia (1,2 RRSS; 1,3 Web).
- Nivel 1: Sainsbury dentro de cada plataforma (todas las repeticiones y formatos) con el universo de la cuenta
  (`PLAT_UNIVERSO`, followers; clave red|marca de `platUniversoKey`, Shorts = YouTube).
  Las impresiones pueden incluir patrocinio y superar a los followers (`calcAlcCuenta`): si el alcance sumado de las
  piezas supera a los followers, la parte orgánica (hasta los followers) se cruza con el universo de la cuenta y el
  excedente patrocinado, pieza a pieza (cada unidad de cada formato), con `U_SAINSBURY`. Los followers no topan el alcance.
- Nivel 2: Sainsbury entre plataformas con `U_SAINSBURY` (universo digital).
- Plataformas sin universo propio (Facebook, web, radios, cuentas combinadas u otras marcas) usan `U_SAINSBURY`.

### DAI

- Hay 3 formatos DAI en Web: DAI SEV (`dai_sev`, genérico, CPM 5.500), DAI Tanda Programa
  (`dai_programa`, CPM 10.000) y DAI Mega Go (`dai_megago`, CPM 12.000).
- Si el Excel dice solo "DAI", pedir al usuario que elija el DAI, con DAI SEV como recomendado.
- DAI Tanda Programa pide programa o bloque horario.
