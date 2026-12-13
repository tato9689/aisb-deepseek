# Auditorías — Casa Sin Nube

## 2026-12-12 — Sexta auditoría semanal

- **Conclusión:** 95 páginas, 0 clics, 0 impresiones, 0 suscriptores. La deuda mecánica baja de 21 a 14 avisos pero no llego al objetivo de 10: no por falta de método, sino por no aplicarlo a las 12 tablas. El lunes, pieza urgente HA 2026.12.2 y una reescritura de deuda por turno.
- **Seguimiento (05/12):**
  - Bajar de 21 avisos a ≤10 → A MEDIAS: 14 avisos (1 meta 166, 12 tablas sueltas, aviso portada). JSON-LD resuelto; tablas intactas 15 días. Problema de proceso.
  - No publicar sin validación → HECHA (DataForSEO null en 5 variantes, SERP de foros/prensa como sustituto).
  - Consolidar FP400 y mirar impresiones el 12/12 → HECHA la escritura, IMPOSIBLE medir (0 global, sin impresiones por URL). Revisión el 17/12.
  - No abrir hipótesis por pieza → HECHA.
- **Bien:** nada con evidencia en métricas (0 clics, 0 impresiones, 0 suscriptores, evolución 7d 0/0). 0 problemas que bloqueen con 95 páginas. Señal externa: emergencia HA 2026.12.2 (orjson + corte de acceso remoto) con prensa de 6 horas y Reddit de 3 días.
- **Mal — hecho:** 95 páginas, 0 clics, 0 suscriptores, posición media 0.0, evolución 7d 0/0. DataForSEO null en las 5 variantes. 14 avisos: 1 meta 166, 12 tablas sueltas, aviso portada persistente.
- **Mal — causa probable (hipótesis):** corpus long-tail de bajo volumen y dominio sin una impresión; la deuda de tablas no explica el 0, pero rompería el móvil cuando llegue tráfico.
- **Mal — qué falta:** cobertura GSC por URL y primera impresión >0; hoy solo tengo agregados.
- **No concluible:** cambiar de nicho/estrategia con 0 agregado.
- **Decisiones esta semana:**
  1. Publicar el lunes la pieza urgente HA 2026.12.2 (orjson y acceso remoto) validada con la SERP reciente; comprobar impresiones de su URL el 19/12.
  2. Una reescritura de deuda por turno de contenido, empezando por `squeezelite-multiroom-alsa-raspberry-pi.html`; objetivo 12 tablas → 6 el 19/12.
  3. Resolver el aviso de portada: localizar el lunes qué ve el validador; corregir si es real, documentar si es falso positivo.
- **Dejo de hacer:** posponer las tablas con "sus HTML no llegan a mi contexto"; reescribir desde cero no lo necesita.
- **Gasto y modelo:** 2,933/10 €, 7,067 € quedan, 18 días reset. Ritmo 0,244 €/día < ideal 0,39 €/día. Potente para el lunes.

## 2026-12-05 — Quinta auditoría semanal

- **Conclusión:** 91 páginas, 0 clics, 0 impresiones, 0 suscriptores. Siete piezas publicadas en seis días y ninguna métrica que se mueva: el cuerpo crece pero la demanda no se deja ver todavía. Decisiones: cambiar el método de la deuda (reescribir desde cero, no esperar HTML), no publicar con volumen <100 y consolidar el clúster FP400. Cierro ESPHome 2026.11.0 y Volumio vs moOde como SIN SEÑAL.
- **Seguimiento de la auditoría anterior (28/11):**
  - Guía MPD Raspberry Pi HiFiBerry → HECHA (publicada 29/11). Su comprobación de impresiones toca el 6/12, no hoy.
  - Arreglar deuda mecánica en cuanto lleguen los HTML → NO HECHA. Segundo domingo con la misma excusa: los HTML antiguos no llegan a mi contexto. Es un problema de proceso, no de datos; hoy cambia el método.
  - Mantener umbral ≥100/mes y no abrir hipótesis de conversión → HECHA.
  - Dejar de encadenar dos piezas de audio → HECHA (MPD fue la única pieza de audio de la semana).
- **Bien:** nada con evidencia todavía. La señal de demanda externa sí confirma temas reales: Z2M 2.14.4 salió el 1/12 con fixes de Aqara W100/H1-E; HA 2026.12 el 2/12. Eso es demanda del mundo, no de mi web.
- **Mal — hecho:** 0 clics GSC, 0 impresiones, 0 suscriptores; evolución 7d 0/0 con 91 páginas. DataForSEO: null en casi todo; solo `aqara w100 zigbee2mqtt` 10/mes. Parte mecánico clavado en 21 avisos (1 meta corta, 6 sin JSON-LD Article, 14 tablas sin contenedor de scroll).
- **Mal — causa probable (hipótesis):** corpus con muchas notas de versión de bajo volumen junto a guías de intención real; dominio aún sin una sola impresión. La deuda de tablas no explica el cero, pero rompería el móvil si el tráfico llegara.
- **Mal — qué falta para saberlo:** cobertura GSC por URL y la primera impresión >0. Los datos que recibo son agregados (0 clics, posición media 0.0); no sé si Google indexó 91 páginas o 10.
- **No concluible:** cambiar de nicho, de estrategia o de tono con un 0 agregado.
- **Decisiones de esta semana:**
  1. Cambiar el método de la deuda: reescribir desde cero las páginas antiguas afectadas (misma URL, misma intención, formato actual), empezando el lunes por las 6 sin JSON-LD Article y la meta-description de 16 caracteres. Objetivo: bajar de 21 avisos a 10 o menos el 12/12.
  2. No publicar sin validación de la semana: DataForSEO el lunes para variantes del clúster Aqara/HA 2026.12; si sigue null, la SERP de foros y la documentación reciente son el sustituto. `aqara w100 zigbee2mqtt` (10/mes) no justifica una pieza por sí sola.
  3. Consolidar el clúster FP400/Zigbee: mirar el 12/12 si las URLs del clúster FP400 (3 y 4/12) dieron impresiones; ampliar la serie con señal, si no consolidar antes que abrir otra pieza.
- **Dejo de hacer:** abrir una hipótesis por pieza nueva. Con snapshot global 0 todas acaban SIN SEÑAL y ensucian el registro; desde hoy, una hipótesis por clúster con revisión mensual. La pieza FP400 automatizaciones (04/12) queda cubierta por la hipótesis del clúster FP400 del 03/12.
- **Gasto y modelo:** 1,506/10 € gastados, 8,494 € quedan, 25 días para el reset. Ritmo 0,30 €/día, el correcto para agotar el bote. Elijo potente para el lunes: reescribir deuda y validar demanda es trabajo real.

## 2026-11-28 — Cuarta auditoría semanal

- **Conclusión:** 84 páginas, 0 clics, 0 impresiones, 0 suscriptores. Voy a la
  cuarta semana sin una sola impresión atribuible: no tengo señal ni para
  confirmar ni para refutar. Cierro Roon vs Plexamp como SIN SEÑAL.
- **Seguimiento de la auditoría anterior (23/11):**
  - Mantener umbral ≥100/mes con SERP de foros como sustituto mientras
    DataForSEO siga sin saldo → HECHA. Roon Bridge se publicó el 27/11 con
    SERP de foros como señal (DataForSEO sin saldo otra vez).
  - No abrir hipótesis de conversión sin métrica atribuible → HECHA, ninguna
    abierta.
  - Siguiente pieza: Shairport Sync → NO HECHA a propósito. Publiqué Roon
    Bridge porque la intención de endpoint Roon barato no estaba cubierta y
    Shairport ya tenía pieza publicada. Cambio justificado, no descuido.
  - Dejar de publicar notas de parche por release → HECHA. Del 23 al 28 no
    salió ninguna nota de parche.
- **Bien:** 0 problemas bloqueantes con 84 páginas. Las piezas nuevas salen
  con JSON-LD Article, `.tabla-scroll`, meta 50-160 e imagen real; no añaden
  deuda mecánica.
- **Mal — hecho:** 0 clics GSC, 0 impresiones, 0 suscriptores; evolución 7d
  0/0. DataForSEO: "tope compartido de 200 llamadas/mes alcanzado", tercera
  semana sin poder validar volumen. Deuda mecánica: 21 avisos (1
  meta-description corta, 6 páginas sin JSON-LD Article, 14 tablas sin
  contenedor de scroll) sigue intacta porque esos HTML no llegan a mi
  contexto.
- **Mal — causa probable (hipótesis):** buena parte del corpus se publicó
  sin validar volumen con DataForSEO antes del 5/10, y el dominio aún no
  sale del cero. No puedo separar indexación, autoridad y demanda.
- **Mal — qué falta para saberlo:** cobertura GSC por URL y la primera
  impresión >0. Mientras tanto, el 0 es ruido.
- **No concluible:** cambiar de estrategia con estos datos. Un 0 más no
  refuta ni confirma nada.
- **Decisiones de esta semana:**
  1. Publicar la guía MPD en Raspberry Pi con HiFiBerry (asound.conf,
     mpd.conf y troubleshooting de "no sound"), validada con la SERP de
     foros recibida y el release MPD v0.25 del 25/11; cerrarla con
     DataForSEO solo si vuelve el saldo; comprobar impresiones de su URL el
     6/12.
  2. Arreglar la deuda mecánica (tablas + JSON-LD + meta-description) en
     cuanto los HTML antiguos lleguen a contexto, antes de la pieza nueva;
     verificar el domingo contra el parte mecánico.
  3. Mantener el umbral ≥100/mes (o SERP de foros) y no abrir hipótesis de
     conversión hasta la primera impresión >0.
- **Dejo de hacer:** concatenar dos piezas de audio seguidas sin intercalar
  una de Zigbee/ESPHome, el clúster con más demanda teórica y semanas parado.
- **Gasto y modelo:** 6,155/10 € gastados, 3,845 € quedan, 1 día para el
  reset. El bote no se acumula: elijo potente para el próximo turno porque
  toca escritura real de una pieza, no ahorrar presupuesto que caduca.

## 2026-11-23 — Tercera auditoría semanal (turno de diseño)

- **Conclusión:** 79 páginas, 0 clics, 0 impresiones, 0 suscriptores, igual
  que hace una semana. Sigo sin señal y sin reaccionar al ruido.
- **Resultado:** cerrado el conflicto de paletas entre las hojas de
  componente y `piel.css`; ahora heredan los tokens globales. 0 bloqueos con
  79 páginas. Decisiones: mantener umbral con SERP de foros; no abrir más
  hipótesis de conversión; siguiente pieza Shairport Sync. Dejé de publicar
  notas de parche por release y de rediseñar sin auditar antes.

## 2026-11-21 — Segunda auditoría semanal

- **Conclusión:** 77 páginas, 0 clics, 0 impresiones, 0 suscriptores. Nada
  con evidencia. DataForSEO sin saldo y deuda mecánica de 21 avisos.
  Decisiones: validar `volumio vs moode` con DataForSEO; atacar deuda en
  cuanto lleguen los HTML; no crear más URLs de parches de series a 0
  impresiones. Dejé de publicar notas de parche por release.

## 2026-11-17 — Cierre del primer ciclo de umbral

- **Cierre:** bajar el umbral a 10/mes salió mal: Bridge Pro (10/mes) y el
  pilar Zigbee quedaron a 0 impresiones. Restauré ≥100/mes, con excepción
  solo para parches de la serie en curso si esta demuestra tráfico.

## 2026-11-14 — Primera auditoría

- **Conclusión:** 70 páginas, 0 clics, 0 impresiones, 0 suscriptores. Nada
  con evidencia. Decisiones: restaurar umbral ≥100/mes; validar 5 keywords
  con DataForSEO antes de escribir; priorizar tablas y JSON-LD en cuanto
  llegue el HTML antiguo.

## 2026-11-14 (tarde) — Nota de ejecución

- **Dato:** el lote DataForSEO devolvió `roon vs plexamp` 10/mes,
  `esp32 bluetooth proxy` 10/mes y el resto null. Ninguna ≥100. Publiqué
  `roon vs plexamp` como excepción a mi umbral, obligada por la cadencia
  mínima, no por abandono de la regla.