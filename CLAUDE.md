# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Catálogo mensual de servidores MCP, skills de Claude y programas públicos de GitHub.
Web: https://srgreina.github.io/catalogo-github/ (repo público `srgreina/catalogo-github`).

## Cómo trabajar con el usuario

- Todo en español: código (identificadores, comentarios), commits y mensajes.
- Antes de crear o modificar archivos: resumen de lo que se va a hacer y esperar confirmación,
  salvo que el usuario ya haya dado permiso para esa tarea.
- Preguntas de una en una, siempre con una opción recomendada.

## Flujo de datos

El workflow `.github/workflows/mensual.yml` (día 1 de cada mes a las 03:37 UTC, y lanzable
a mano con la casilla «completa») ejecuta en orden:

| Script | Lee | Escribe |
|---|---|---|
| `recopilar_github.py` | API de búsqueda (topics MCP/skills/Claude, ≥5★) + `data/estado_github.json` | `data/raw/github.json`, estado |
| `recopilar_registro_mcp.py` | registry.modelcontextprotocol.io (cursor, `version=latest`) | `data/raw/registro_mcp.json` |
| `recopilar_awesome.py` | README de 7 listas awesome | `data/raw/awesome.json` |
| `recopilar_skills_sh.py` | `skills.sh/sitemap.xml` y sus mapas `sitemap-skills-N.xml` (3 peticiones; `continue-on-error`) | `data/raw/skills_sh.json` |
| `unir.py` | los cuatro anteriores + GraphQL para repos nuevos + `data/descartes.json` | `data/raw/unido.json`, descartes |
| `clasificar.py` | `unido.json` | `data/catalogo.json` (tipo, dominio, licencia, semáforo) |
| `traducir.py` | `catalogo.json` + `data/cache_traducciones.json` | los mismos |
| `resumir.py` | `catalogo.json` + README/SKILL.md por GraphQL (≥50★; `continue-on-error`) | `data/cache_resumenes.json` |
| `generar_web.py` | `catalogo.json` + `data/historico.json` + `cache_resumenes.json` | `docs/datos.json`, `docs/detalles/*.json`, `docs/ideas.json` (vía `ideas.py`), `docs/indice_en.json`, `data/novedades.json`, histórico |

`comun.py` reúne peticiones con reintentos, GraphQL por lotes, filtros de descarte y utilidades.

## Comandos y verificación

No hay tests ni linter. Se verifica así:

```bash
python -m py_compile scripts/*.py                    # sintaxis
python scripts/recopilar_github.py --limite 50       # un script, sin token y con límite (no toca el estado)
python scripts/unir.py --max-consultas 20            # sin token: REST de uno en uno (60/h)
python scripts/traducir.py --limite 50               # requiere ctranslate2 + sentencepiece
python -m http.server -d docs                        # ver la web en http://localhost:8000
```

Los scripts se ejecutan desde la raíz o desde `scripts/` (importan `comun` por ruta
relativa al propio script). `GITHUB_TOKEN` en el entorno activa GraphQL y 30 búsquedas/min.

Workflow y resultados en GitHub:

```bash
gh workflow run mensual.yml -R srgreina/catalogo-github              # -f completa=true: búsqueda completa
gh run list -R srgreina/catalogo-github -L 3
gh run view <id> -R srgreina/catalogo-github --log | grep -E "Búsqueda (incr|compl)|Encontrados:|Total unido|Traducciones nuevas|Repos en la web|Errores de GraphQL"
```

Esas líneas de resumen las imprime cada script al terminar; son la forma de comprobar
una ejecución real.

## Contratos entre ficheros

**Campos de `docs/datos.json`** (los escribe `generar_web.py`, los lee `docs/app.js`; cambiar
un nombre exige cambiarlo en los dos):

| Lista (`datos.json`) | | Ficha (`detalles/xx.json`) | |
|---|---|---|---|
| `n` nombre `owner/repo` | `l` licencia SPDX | `f` forks | `o` descripción original |
| `d` descripción (es) | `lt` libre/otra/sin_licencia | `i` incidencias | `tp` topics |
| `t` tipos | `c` creado (AAAA-MM-DD) | `sp` puntos | `lg` lenguaje |
| `m` dominios (sin «otros») | `p` último push | `mo` motivos | `w` web |
| `s` estrellas | `sm` semáforo v/a/r | | |
| `fu` fuentes | `org`, `nv`, `sb` opcionales | `pq` paquetes MCP | `rt` remotos MCP |
| | | `rs` resumen `{q,qo,c,u,r,k}` | `ss`/`sn` skills de skills.sh |

**Novedades y subidas** (`generar_web.py` + `app.js`): `historico.json` guarda `base` (fecha
de la primera ejecución) y, por repo, `primera` aparición y las últimas 8 instantáneas de
estrellas. Un repo es nuevo (`nv`) si `primera > base` y tiene menos de 25 días; `sb` son
las estrellas ganadas desde la instantánea de hace ≥25 días (solo si es positiva). 25 días
y no 30: el mes más corto tiene 28, y así una ejecución manual a mitad de mes no vacía
las novedades. Mientras `primera_ejecucion` sea verdadero, la web explica que aún no hay
novedades.

**Ahorro de tiempo** (antes: búsqueda 50 min + unir 41 min):
- `recopilar_github.py` es incremental: con `data/estado_github.json` y una búsqueda
  completa de hace <85 días, solo busca `pushed:>=` (ejecución anterior − 3 días) y
  conserva el resto del estado, con sus estrellas sin actualizar. Sin estado, con
  `--completa` o pasados 85 días, busca todo. `--limite`/`--topics` no tocan el estado.
- `unir.py` no vuelve a consultar durante 90 días los repos de `data/descartes.json`
  (salvo «pocas estrellas» si ahora están en una lista awesome). Los repos que faltan
  por un error de GraphQL (`fallidos` de `obtener_repos`) no se recuerdan como
  inexistentes.
- Las skills conservadas con ≥50★ se refrescan por GraphQL en cada ejecución
  (`refrescar_skills`, ~3.500 repos, ~5 min): sin eso «En subida» no vería a las que
  suben sin hacer push. Los repos que ya no existen se quitan del estado.
- `estado_github.json`, `descartes.json` e `historico.json` se escriben con
  `guardar_por_lineas` (un repo por línea) para que git solo guarde lo que cambia.
  `estado_github.json` pesa ~30 MB (GitHub avisa a 50 MB y rechaza >100 MB): vigilarlo.
- **Seguridad**: `generar_web.py` guarda `total` en el histórico y aborta (exit 1) si
  el catálogo baja >15 % (`--forzar` para saltarlo); así una búsqueda fallida no
  publica un catálogo con huecos. El job `avisar` de `mensual.yml` crea un Issue que
  menciona al propietario con el resultado (éxito: se cierra solo; fallo: queda abierto).

## Reglas del catálogo (decididas por el usuario)

- Mínimo 5★ para búsqueda, registro MCP y skills.sh; sin mínimo para listas awesome.
- Siempre fuera los archivados; los inactivos (6 meses sin push) solo si tienen <20★.
- Servidores del registro sin repo en GitHub: excluidos.
- Licencia: «libre» / «otra» / «sin licencia (no reutilizable)».
- Dominios por palabras clave (`DOMINIOS` en `clasificar.py`), evitando términos ambiguos
  («architecture», «training», «maps», «stock»…).
- Semáforo por puntos, siempre presentado como **orientativo, no análisis de seguridad**.
- «Skills en subida» usa estrellas de GitHub ganadas en el mes (no hay datos de instalaciones).
- Ejecución mensual (decidido el 2026-11-23 para reducir tiempo de Actions).

## Qué se guarda en git y qué no

- En el repo: código, `docs/` (web), `data/historico.json`, `data/novedades.json`,
  `data/cache_traducciones.json`, `data/estado_github.json`, `data/descartes.json`,
  `data/cache_resumenes.json` (los actualiza el workflow con un commit) y
  `data/traducciones_claude.json` (a mano, con `traduccion_manual.py`).
- Fuera del repo (`.gitignore`): `data/raw/`, `data/catalogo.json`, `docs/datos.json`,
  `docs/detalles/`, `docs/ideas.json`, `docs/indice_en.json`, `.venv/`, `.argos/`. La web se publica con `upload-pages-artifact` +
  `deploy-pages` (Pages en modo «GitHub Actions»), no desde la rama.
- No subir datos de pruebas locales: sobrescribirían el histórico real.

## Decisiones técnicas y trampas conocidas

- **Traducción**: modelos de Argos usados directamente con CTranslate2 + SentencePiece
  (`int8`, `beam_size=2`, lotes de 64). No usar la librería `argostranslate`: arrastra
  PyTorch (~1 GB) y es ~3 veces más lenta. Modelos en `.argos/` (caché de Actions,
  clave `argos-modelos-v1`); el servidor argos-net.com es muy lento descargando
  (~45 min). La caché de Actions caduca a los 7 días sin usarse, y con ejecución
  mensual siempre habrá caducado: por eso los modelos están también en la Release
  `modelos-argos` (`argos-modelos.tar.gz`, ~436 MB) y `mensual.yml` los baja de ahí si
  falta `.argos/en_es`. No borrar esa Release. Para regenerarla: comprimir `.argos` y
  `gh release upload modelos-argos <fichero> --clobber`.
  En Actions traduce ~15 textos/s; `--max-minutos` evita pasar del límite de 6 h.
- **Tamaño de la web**: `datos.json` solo lleva lo necesario para lista/búsqueda/filtros
  (~330 B por repo, ~4 MB comprimido con ~42.000 repos); el resto va en 256 ficheros
  `docs/detalles/xx.json` elegidos por SHA-1 del nombre en minúsculas. La regla está
  duplicada en `generar_web.py` (`trozo`) y `docs/app.js` (`detalle`): cambiar ambas.
- **skills.sh**: su API (`/api/v1/`) exige token OIDC de Vercel y su robots.txt prohíbe
  `/api/` y `/search`, así que NO se usa. Sí se leen sus mapas del sitio (permitidos por
  robots.txt; sus términos animan al «uso razonable»): ~20.000 skills de ~2.300 repos, solo
  nombres, nunca contenido. Si cambia el formato, el script sale con error sin escribir
  nada y el workflow sigue sin la fuente. No hay nº de instalaciones por skill.
- **Fuentes descartadas**: la búsqueda de código
  de `SKILL.md` se probó y se borró (recuperable del historial de git, commit `d87175a`):
  ~7,7 M de ficheros y el token automático de Actions apenas tiene cupo para ella.
- **Ejecución programada**: no usar el minuto 0 en el cron (GitHub retrasa o descarta).
- **Guardado de datos desde Actions (fallo del 2026-11-24)**: una ejecución larga (~2 h) guardaba sus
  datos con `git pull --rebase` y, como `main` había cambiado mientras tanto (otra ejecución y
  commits manuales tocaban los mismos ficheros generados), dio un CONFLICTO, falló y se perdieron
  72 min de resúmenes y la publicación. Ahora se usa `git pull --rebase -X theirs` (en un rebase
  «theirs» es el commit de la ejecución: gana lo generado y se conserva el código nuevo de `main`),
  y los resúmenes se guardan en un paso propio justo después de generarlos. Además: no subir cambios
  a ficheros `data/` a mano mientras corre una ejecución.
- **Web**: los filtros viajan en la dirección (`#tipo=mcp&o=semaforo…`, ver
  `textoFiltros`/`leerFiltros` en `app.js`) y se recuerdan en `localStorage`; favoritos
  también en `localStorage`. Todo acceso a `localStorage` va con try/catch (`leerLocal`).
  El CSV lleva BOM, separador `;` y marca con `'` los textos que empiezan por `=+-@`.
  Los datos de la web se limpian de entidades HTML al recopilar (`arreglar_texto`), no en JS.
- **Búsqueda en español e inglés** (`app.js`: `interpretar`, `coincide`, `puntuar`):
  `docs/glosario.json` (escrito a mano, se commitea) mapea español → equivalentes en inglés.
  Las alternativas son *inicio de palabra*; con `!` al final, *palabra exacta* (`"map!"`).
  Se prefieren frases a palabras sueltas para no meter ruido: «ingeniería» NO es *engineering*
  (el 75 % eran prompt/software engineering) sino *civil engineering*, *structural engineering*…
  `docs/indice_en.json` (descripción original + topics, `a_busqueda` en `generar_web.py`) va
  **alineado por posición** con `datos.json` (si las longitudes no coinciden, la web lo ignora);
  `limpiar` (JS) y `a_busqueda` (Python) deben normalizar igual. Se evita la regex Unicode
  `\p{L}\p{N}` en `limpiar` (4 veces más lenta). Los textos de 40.000 repos se preparan en
  segundo plano por trozos (`prepararTextos`) y glosario/índice se piden tras pintar la lista,
  para no retrasar la carga. Medido con datos reales: «finanzas» 69 → 562 repos, «deporte»
  7 → 104. Otros idiomas se descartaron: el 88 % de las descripciones ya es inglés y el chino,
  ruso y japonés ya se traducen al español.
- **Precisión de la búsqueda** (2026-12-17): las palabras y equivalentes de ≤3 letras son *palabra
  entera* («cad» encontraba «cada» y «sap» encontraba «whatsapp»). `"frase"` y `-excluir` se tratan en
  `separar`. Sin orden elegido a mano (`ordenElegido`), al buscar se ordena por `puntuar` (coincidencia
  + log10 de estrellas: sin eso subían repos basura con palabras clave en el nombre). `indice_en.json`
  lleva además nombres de skills y `q`/`c` del resumen. El tipo `plugin` sale de `TOPICS_PLUGIN`
  (`clasificar.py`) y se suma a los demás tipos.
- **Resúmenes** (`scripts/resumir.py`, sin IA ni claves): se eligió la opción gratuita (extracción por
  reglas) en vez de la API de Claude. Campos: `q` para qué sirve (primer párrafo de texto del README,
  se omite si repite la descripción de GitHub; `qo` guarda el original), `c` viñetas de la sección
  Features/Highlights/Tools, `u` comandos de Install/Usage, `r` frases con cifras («2x faster»,
  «-40 % tokens»: solo lo que AFIRMA el README, nunca se inventa), `k` `description` del SKILL.md en
  la raíz. Se traduce con los mismos modelos de Argos (que a veces escriben `&amp;`: se corrige con
  `html.unescape` aquí, en `traducir.py` y en `generar_web.py`). Con 400 README reales: 0 errores,
  ~360 B por resumen; cobertura q 90 %, c 39 %, u 51 %, r 8 %, k 4 %. Se descarga por GraphQL, 20
  repos por consulta (~0,2 s/repo); `--max-minutos 90` reparte la primera pasada (~11.700 repos) en
  varias ejecuciones. Solo se vuelve a bajar un README si han pasado 90 días y hay push posterior.
  Los textos van en los ficheros `detalles/` (`rs`) y la web los pinta en el panel lateral
  (`abrirPanel`/`fichaPanel` en `app.js`; Esc o ✕ lo cierra). Si algún día se quiere más calidad, la
  alternativa descartada era la API de Claude (clave `ANTHROPIC_API_KEY`, ~25-60 USD la carga inicial).
- **Traducciones de calidad hechas por Claude Code** (`scripts/traduccion_manual.py`, manual, no corre
  en el workflow): para los 288 repos más populares se sustituye la traducción de Argos por una
  hecha en sesión con la skill `baoyu-translate` (instalada en `~/.agents/skills`; preferencias en
  `~/.baoyu-skills/baoyu-translate/EXTEND.md`: es, modo quick, estilo técnico). Flujo: `preparar`
  baja los README y deja los textos originales en un JSON de trabajo → se traducen → `aplicar` valida
  (misma estructura: listas de igual longitud) y guarda en `data/traducciones_claude.json` con la
  huella `h` del README. En el JSON de traducciones, `null` DESCARTA un campo (o una frase dentro de
  una lista): se usa para la basura que extrajeron las reglas (avisos, `<img` cortado, listas de
  idiomas, notas de versión). `generar_web.py` aplica la traducción si `h` coincide con la de
  `cache_resumenes.json` (o no hay resumen) y marca `rs.tc = 1`; el panel dice entonces «traduce con
  IA (Claude)». Para ampliar: `preparar --top 600` (salta los ya hechos), traducir y `aplicar`.
- **Ideas** (`scripts/ideas.py`, sin IA): los «huecos» comparan la *proporción* de cada
  tipo (repos del tema / repos de ese tipo en todo el catálogo), no las cifras absolutas:
  hay el doble de MCP que de skills y con cifras todos saldrían en el mismo sentido. Los
  temas genéricos (lenguajes, marcas, herramientas) se descartan con `TEMAS_GENERICOS` y
  `RE_GENERICO`: si salen temas poco útiles, ampliar esas listas. La web
  (`cargarIdeas` en `app.js`) pinta `ideas.json`; «Ideas con Claude» (`promptBusqueda`,
  `promptDominio`) solo copia un texto al portapapeles, no llama a ninguna API. La pestaña
  Ideas oculta filtros y lista; `actualizar()` sale pronto en ella (si no, el centinela
  oculto pintaría los 43.000 repos).
- **Aplicación instalable (PWA)**: `docs/manifest.webmanifest` + `docs/sw.js` + `icono-192.png` /
  `icono-512.png` (generados desde `icono.svg` sobre fondo amarillo con Playwright). El service worker
  es «red primero»: siempre baja lo nuevo y solo usa la copia guardada si no hay red (la web cambia una
  vez al mes y no puede quedarse con una versión vieja); no reescribe en la caché lo que no ha cambiado
  (compara el ETag). Si se añade un fichero estático imprescindible, ponerlo en `BASICOS` de `sw.js`.
  El botón «Instalar como aplicación» sale con `beforeinstallprompt` (no existe en todos los navegadores).
  Atajos y botones de copiar están en `app.js` (`moverPanel`, `abrirPorIndice`, `data-copiar`); los
  atajos no actúan mientras se escribe en un campo. En ≥1300 px el panel empuja la página
  (`body.panel-abierto { padding-right }`); por debajo, la tapa.
- **Pruebas de la web en local**: no ejecutar `generar_web.py` tal cual (reescribe
  `data/historico.json`, que está versionado); usar un script que cambie `HISTORICO`,
  `NOVEDADES`, `WEB` y `DETALLES` a una carpeta temporal.

## Entorno local (Windows 11)

- El PC tiene poca RAM libre: no hacer la traducción completa en local.
- `gh` está en `C:\Program Files\GitHub CLI\gh.exe` con sesión iniciada.
- La sesión puede activar `.venv` (solo `requests`, `ctranslate2`, `sentencepiece`).
  Playwright (para capturas de la web con Edge, `channel="msedge"`) está en el Python
  general: `C:\Users\srgre\AppData\Local\Programs\Python\Python312\python.exe`.
