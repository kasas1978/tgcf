# TGCF (tgcf.appsfas.com)

PWA estática sin dependencias: `index.html` (toda la app), `tablas.js` (puntos del Anexo II), `leyes.json` + `normas.js` (texto literal de las normas y visor), `img/` (dibujos del Anexo I), `sw.js`.

## Instrucciones del propietario
- Responde en castellano y sin tecnicismos.
- No publiques (push a `main`) sin su confirmación expresa. Antes di repositorio y rama.
- No borres ni cambies `CNAME`.
- No resumas quitando cosas: texto literal completo aparte, explicación punto por punto y avisar de lo que no se incluya. No inventes nada.
- En cada cambio sube `VERSION` en `index.html`, `tgcf-vN` en `sw.js` y, si hay novedades, `NOV.id` y `NOV.items`.

## Datos (Orden DEF/15/2026, BOE-A-2026-1379; cotejados el 23/12/2026)
- `tablas.js`: las cuatro tablas del Anexo II, casilla a casilla. En la carrera, el BOE escribe 16:22 a 16:54 entre 15:14 y 16:02: aquí son 15:22 a 15:54 (errata probable, avisada en la app). En agilidad, mujeres 41-45, 13,6 y 13,7 dan menos que 13,8: se respeta.
- `MARCAS`: tablas del Anexo III, por fases. `PROCESOS`: nombre, índice en `MARCAS`, apartado en `leyes.json` y tabla de más de 45 (1 = la del apartado sexto, 2 = la orden no dice nada).
- Agilidad: solo con menos de 45 años (art. 10.1), aunque la tabla llegue a 45. Las centésimas se quitan (Anexo I, 1.3.c.4), no se redondean.
- Orden de las pruebas: flexiones, plancha, agilidad y 2.000 m (Anexo I).
- La Subsecretaría puede cambiar los tres anexos (disp. final 1.ª): mira en el BOE si hay modificaciones antes de tocar datos.
- `data-ley="o15/a12"` abre ese artículo; `data-ir="mar"` cambia de apartado (`calc`, `mar`, `pru`, `ley`).
- Falta: instrucciones internas de cada ejército (la IG 60-28 del Aire, 3.ª revisión, tendría cuatro niveles de apto según la prensa) y la OM 54/2014.
