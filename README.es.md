<a href="README.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/gb.svg" width="24" alt="English"> English</a> &nbsp;|&nbsp; <a href="README.es.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="24" alt="Español"> <b>Español</b></a> &nbsp;|&nbsp; <a href="README.ca.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es-ct.svg" width="24" alt="Català"> Català</a>

> Nota: los documentos enlazados en `docs/` están en inglés.

# AceleraSEO

> El **estratega SEO autónomo** de código abierto. No es otro panel de datos: es un motor de decisión que detecta tus posiciones reales, decide la estrategia ganable para *tu* negocio, actúa y aprende de los resultados.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status: Active development](https://img.shields.io/badge/status-active%20development-green.svg)](./docs/ROADMAP.md)

---

## Por qué existe

Ahrefs, Semrush y compañía son **bibliotecas de datos**. Te entregan 10.000 palabras clave y un número de dificultad, y dejan el pensamiento SEO real en manos de un experto humano. Cuestan entre 100 y 600 €/mes, encierran tus datos en su nube y nunca tocan tus señales reales de rendimiento.

**AceleraSEO es el experto, no la biblioteca.** Se conecta a *tu propio* Google Search Console y GA4, entiende el contexto de tu negocio y ejecuta un bucle de retroalimentación cerrado:

```
  SENSE  →  DECIDE  →  ACT  →  LEARN  →  (repeat)
```

- **Código abierto** (MIT): audítalo, extiéndelo, aloja tu propia instancia.
- **Trae tu propia clave de API**: pagas por uso los datos de mercado en lugar de suscripciones fijas.
- **Tus datos siguen siendo tuyos**: se ejecuta en tu máquina / tu servidor.

## Lo que NO es (alcance honesto)

Hicimos la investigación para que tú no persigas promesas imposibles:

- ❌ **No posee un índice de enlaces entrantes a escala web.** Ahrefs gasta ~300 M$ al año en infraestructura (456 mil millones de páginas, 35 billones de backlinks). Ningún proyecto de código abierto puede replicarlo. Para datos de backlinks, AceleraSEO se integra con APIs de terceros usando *tu* clave: no finge ser un rastreador de toda la web.
- ❌ **No puede forzar la indexación de páginas normales en Google.** La Indexing API de Google solo acepta `JobPosting` / `BroadcastEvent`; la URL Inspection API es de solo lectura. Quien prometa «indexación instantánea en Google para entradas de blog» está haciendo un mal uso de la API (riesgo de penalización).
- ❌ **No garantiza «posicionar el nº 1 rápido».** El posicionamiento se acumula con autoridad + tiempo. Lo que AceleraSEO *sí* hace es elegir las **batallas que puedes ganar ahora**: reduce el tiempo hasta el impacto mediante estrategia, no por magia.

## Lo que realmente hace

**Alcance** indica cómo lo usas hoy: **UI** = una pestaña del panel; **API** = implementado,
probado y expuesto por HTTP, pero aún sin pantalla; **UI (collect)** = puedes conectar
Google y ejecutar la recolección desde la pestaña **Settings**, pero los datos recolectados aún
no tienen pantalla. Los datos de Search Console se muestran en la pestaña **Rankings**, agregados por consulta (las consultas
por debajo de un umbral mínimo de impresiones, 10 por defecto, se ocultan). Dar interfaz al resto de filas son los pasos 4–5 de [docs/PLAN.md](./docs/PLAN.md)
(los pasos 1–2, conectar Google y ejecutar SENSE desde la UI, están hechos).

| Capa | Capacidad | Fuente de datos | Alcance |
|-------|-----------|-------------|-------|
| **SENSE** | Posición, clics, impresiones, posición media y CTR reales (16 meses) | Google Search Console API | **UI** |
| **SENSE** | Tráfico, conversiones (eventos clave de GA4) e ingresos por página de destino | GA4 Data API | **UI (collect)** |
| **SENSE** | Conversiones por página de destino, de origen propio (sin etiqueta, sin cookies) | El endpoint propio de tu sitio WordPress | **UI (collect)** |
| **SENSE** | Auditoría técnica (presencia de schema, meta, encabezados, canonicals, enlaces rotos, contenido escaso) | Rastreador local integrado | **UI** |
| **SENSE** | Mercado: volúmenes, dificultad, competidores | DataForSEO (tu clave); solo para competidores, también la API gratuita de Brave Search × tus propias consultas de GSC | **UI** |
| **DECIDE** | Clasificación del negocio + estrategia de palabras clave ganables | Razonamiento LLM sobre lo anterior | **UI** |
| **ACT** | Indexación instantánea en Bing/Yandex/Naver/Seznam/Yep | Protocolo IndexNow | API |
| **ACT** | Estado de indexación por URL, bajo demanda | URL Inspection API (lectura) | API |
| **ACT** | Recomendaciones on-page / de contenido (aprobadas por una persona) | Motor de estrategia | API |
| **LEARN** | Medir el resultado real, ajustar la estrategia, repetir el bucle | Retroalimentación de GSC + GA4 | API |

No implementado, a pesar de lo que decían versiones anteriores de esta tabla: **Core Web Vitals** no
se miden, el **monitoreo y las alertas** del estado de indexación no existen (la comprobación es una
única llamada bajo demanda, sin programador), y **SerpApi** tiene un campo de configuración pero ningún
adaptador. Seguimiento en [docs/PLAN.md](./docs/PLAN.md).

## El cerebro de la estrategia

El principal diferenciador. Dado un sitio, clasifica la situación y se adapta:

- **Sitio nuevo, sin autoridad** → geolocal + cola larga de baja dificultad (ganable en semanas).
- **Sitio con mucho tráfico** → defender posiciones + expandirse a términos competitivos.
- **E-commerce** → intención transaccional, optimización de productos/categorías.
- **SaaS / blog** → embudo informativo + clústeres de autoridad temática.

Ordena las palabras clave no por volumen bruto, sino por **`intención × volumen ÷ dificultad`** en relación con *tu autoridad actual*.

## Seguridad ante todo (límites de autonomía)

Un agente que reescribe sin supervisión el sitio de un negocio en producción es un riesgo. AceleraSEO usa por defecto **`AUTONOMY_MODE=none`**: *propone*, tú *apruebas*. Los niveles superiores de autonomía son opcionales y tienen topes diarios estrictos.

Los registros no contienen secretos: el motor oculta `code`, `state` y cualquier valor de consulta con aspecto de token/clave/secreto en el registro de acceso de uvicorn (p. ej., el callback OAuth de Google muestra `code=[redacted]`), y los fallos del intercambio OAuth registran solo el tipo de error.

## Arquitectura

Hexagonal (puertos y adaptadores). Consulta [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

- `apps/engine` — motor de estrategia en Python (FastAPI) + adaptadores
- `apps/dashboard` — interfaz en Next.js
- `docs/` — arquitectura, ADR, investigación sobre límites de las API

## Inicio rápido

Requiere Docker. **No hacen falta claves de API para probarlo**: el cerebro de la estrategia recurre a un
modo sin claves y aun así produce un plan completo.

```bash
git clone https://github.com/Pep190272/AceleraSEO.git
cd AceleraSEO
cp .env.example .env          # API keys can stay empty to run keyless
# Required: a shared token for the engine's write and paid endpoints (503 without it).
python -c "import secrets; print('ENGINE_API_TOKEN=' + secrets.token_hex(32))" >> .env
docker compose up             # engine → http://localhost:8000  (API docs at /docs)
```

Para obtener también el panel:

```bash
docker compose -f docker-compose.demo.yml up --build
# dashboard → http://localhost:3000   (reads ENGINE_API_TOKEN from .env; refuses to start without it)
```

Abre http://localhost:3000, ve a **Strategy**, pega unas cuantas palabras clave y obtendrás un
plan priorizado. Deténlo con `docker compose down` (o `docker compose -f docker-compose.demo.yml down`).

Esta pila es la configuración de **demo compartida** (`DEMO_MODE=true` en
`docker-compose.demo.yml`): funciona sin claves, la pestaña **Settings** es de solo lectura, y
conectar Google o ejecutar una recolección SENSE se rechaza. Solo `ENGINE_API_TOKEN` se lee
de `.env`; ninguna otra clave llega al motor.

### Tu propia instancia, con el panel

Para usar tus propias claves y tu cuenta de Google, ejecuta el motor desde `docker-compose.yml` (lee
`.env`) y el panel con Node.js 22:

```bash
docker compose up -d                                   # engine → http://localhost:8000
cd apps/dashboard
npm install
# the dashboard needs the same token as the engine (ENGINE_URL defaults to http://localhost:8000)
echo "ENGINE_API_TOKEN=<the value in ../../.env>" > .env.local
npm run dev                                            # dashboard → http://localhost:3000
```

Después añade tus claves de API desde la pestaña **Settings**, sin editar archivos, y conecta Google
desde ahí.

Qué te aporta cada clave opcional y qué sigue funcionando sin ella:
[docs/API-LIMITS.md](./docs/API-LIMITS.md).

## Estado

**En desarrollo activo.** El motor implementa el bucle completo Sense → Decide → Act → Learn;
el panel expone actualmente Decide (Strategy), el análisis de competidores, la auditoría
técnica, la conexión con Google y la ejecución de una recolección SENSE (Settings), y qué posiciona y
qué está cayendo, con las conversiones de la página principal de cada consulta (Rankings). ACT y LEARN
son accesibles por la API mientras se construyen sus pantallas.

### Fuentes de conversión

SENSE lee las conversiones por página de destino de una única fuente, elegida en Settings → Conversions
(`conversions_source`):

| Valor | Lee de | Necesita |
|---|---|---|
| `ga4` | Eventos clave de GA4 | `ga4_property_id` y la conexión con Google |
| `wordpress` | El endpoint propio del sitio (origen propio, sin cookies) | `wp_conversions_url` y `wp_conversions_key` |
| `none` | Nada; las conversiones se omiten | |

Si se deja vacío, equivale a `ga4` cuando hay un ID de propiedad de GA4 configurado y a `none` en caso contrario, de modo que las
instalaciones existentes siguen funcionando. El contrato del endpoint está en
[docs/plans/first-party-conversions.md](./docs/plans/first-party-conversions.md).

Cada recolección guarda sus recuentos por ruta y tipo en `conversion_signals` (los totales de GA4 con el
tipo `ga4_key_event`). `GET /sense/rankings` añade `conversions` a cada fila: las
conversiones de la página principal de la consulta (la que más clics tiene en la ventana) en la última recolección,
o `null` cuando la fuente es `none` o aún no se ha recolectado nada. Las conversiones pertenecen
a las páginas, no a las consultas, así que las consultas que llegan a la misma página muestran el mismo recuento.

- Estado honesto, por hito: [docs/ROADMAP.md](./docs/ROADMAP.md)
- Qué se construye a continuación, y en qué orden: [docs/PLAN.md](./docs/PLAN.md)

## Licencia

MIT — consulta [LICENSE](./LICENSE).
