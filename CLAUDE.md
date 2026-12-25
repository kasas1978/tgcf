# TGCF (tgcf.appsfas.com)

PWA estática sin dependencias: `index.html` (toda la app), `tablas.js` (puntos del Anexo II), `leyes.json` + `normas.js` (texto literal de las normas y visor), `img/` (dibujos del Anexo I), `sw.js`.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo. No borres ni cambies `CNAME`.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.

## Versión
- En cada cambio sube `VERSION` en `index.html`, `tgcf-vN` en `sw.js` y, si hay novedades, `NOV.id` y `NOV.items`.

## Datos (Orden DEF/15/2026, BOE-A-2026-1379; cotejados el 23/12/2026)
- `tablas.js`: las cuatro tablas del Anexo II, casilla a casilla. En la carrera, el BOE escribe 16:22 a 16:54 entre 15:14 y 16:02: aquí son 15:22 a 15:54 (errata probable, avisada en la app). En agilidad, mujeres 41-45, 13,6 y 13,7 dan menos que 13,8: se respeta.
- `MARCAS`: tablas del Anexo III, por fases. `PROCESOS`: nombre, índice en `MARCAS`, apartado en `leyes.json` y tabla de más de 45 (1 = la del apartado sexto, 2 = la orden no dice nada).
- Agilidad: solo con menos de 45 años (art. 10.1), aunque la tabla llegue a 45. Las centésimas se quitan (Anexo I, 1.3.c.4), no se redondean.
- Orden de las pruebas: flexiones, plancha, agilidad y 2.000 m (Anexo I).
- La Subsecretaría puede cambiar los tres anexos (disp. final 1.ª): mira en el BOE si hay modificaciones antes de tocar datos.
- `data-ley="o15/a12"` abre ese artículo; `data-ir="mar"` cambia de apartado (`calc`, `mar`, `pru`, `ley`).
- Falta: instrucciones internas de cada ejército (la IG 60-28 del Aire, 3.ª revisión, tendría cuatro niveles de apto según la prensa) y la OM 54/2014.
