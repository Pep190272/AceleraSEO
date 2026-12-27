<a href="README.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/gb.svg" width="24" alt="English"> English</a> &nbsp;|&nbsp; <a href="README.es.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es.svg" width="24" alt="Español"> Español</a> &nbsp;|&nbsp; <a href="README.ca.md"><img src="https://raw.githubusercontent.com/lipis/flag-icons/main/flags/4x3/es-ct.svg" width="24" alt="Català"> <b>Català</b></a>

> Nota: els documents enllaçats a `docs/` són en anglès.

# AceleraSEO

> L'**estrateg SEO autònom** de codi obert. No és un altre tauler de dades: és un motor de decisió que detecta les teves posicions reals, decideix l'estratègia guanyable per al *teu* negoci, actua i aprèn dels resultats.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status: Active development](https://img.shields.io/badge/status-active%20development-green.svg)](./docs/ROADMAP.md)

---

## Per què existeix

Ahrefs, Semrush i companyia són **biblioteques de dades**. Et lliuren 10.000 paraules clau i un número de dificultat, i deixen el pensament SEO real en mans d'un expert humà. Costen entre 100 i 600 €/mes, tanquen les teves dades al seu núvol i mai no toquen els teus senyals reals de rendiment.

**AceleraSEO és l'expert, no la biblioteca.** Es connecta al *teu propi* Google Search Console i GA4, entén el context del teu negoci i executa un bucle de retroalimentació tancat:

```
  SENSE  →  DECIDE  →  ACT  →  LEARN  →  (repeat)
```

- **Codi obert** (MIT): audita'l, estén-lo, allotja la teva pròpia instància.
- **Porta la teva pròpia clau d'API**: pagues per ús les dades de mercat en lloc de subscripcions fixes.
- **Les teves dades continuen sent teves**: s'executa a la teva màquina / el teu servidor.

## El que NO és (abast honest)

Vam fer la recerca perquè tu no persegueixis promeses impossibles:

- ❌ **No té un índex d'enllaços entrants a escala web.** Ahrefs gasta ~300 M$ l'any en infraestructura (456 mil milions de pàgines, 35 bilions de backlinks). Cap projecte de codi obert no ho pot replicar. Per a dades de backlinks, AceleraSEO s'integra amb APIs de tercers fent servir la *teva* clau: no fingeix ser un rastrejador de tota la web.
- ❌ **No pot forçar la indexació de pàgines normals a Google.** La Indexing API de Google només accepta `JobPosting` / `BroadcastEvent`; la URL Inspection API és de només lectura. Qui prometi «indexació instantània a Google per a entrades de blog» fa un mal ús de l'API (risc de penalització).
- ❌ **No garanteix «posicionar el núm. 1 ràpid».** El posicionament s'acumula amb autoritat + temps. El que AceleraSEO *sí* fa és triar les **batalles que pots guanyar ara**: redueix el temps fins a l'impacte mitjançant estratègia, no per màgia.

## El que realment fa

**Abast** indica com ho fas servir avui: **UI** = una pestanya del tauler; **API** = implementat,
provat i exposat per HTTP, però encara sense pantalla; **UI (collect)** = pots connectar
Google i executar la recol·lecció des de la pestanya **Settings**, però les dades recol·lectades encara
no tenen pantalla. Les dades de Search Console es mostren a la pestanya **Rankings**, agregades per consulta (les consultes
per sota d'un llindar mínim d'impressions, 10 per defecte, s'oculten). Donar interfície a la resta de files són els passos 4–5 de [docs/PLAN.md](./docs/PLAN.md)
(els passos 1–2, connectar Google i executar SENSE des de la UI, estan fets).

| Capa | Capacitat | Font de dades | Abast |
|-------|-----------|-------------|-------|
| **SENSE** | Posició, clics, impressions, posició mitjana i CTR reals (16 mesos) | Google Search Console API | **UI** |
| **SENSE** | Trànsit, conversions (esdeveniments clau de GA4) i ingressos per pàgina de destinació | GA4 Data API | **UI (collect)** |
| **SENSE** | Conversions per pàgina de destinació, de font pròpia (sense etiqueta, sense galetes) | L'endpoint propi del teu lloc WordPress | **UI (collect)** |
| **SENSE** | Auditoria tècnica (presència de schema, meta, encapçalaments, canonicals, enllaços trencats, contingut escàs) | Rastrejador local integrat | **UI** |
| **SENSE** | Mercat: volums, dificultat, competidors | DataForSEO (la teva clau); només per a competidors, també l'API gratuïta de Brave Search × les teves pròpies consultes de GSC | **UI** |
| **DECIDE** | Classificació del negoci + estratègia de paraules clau guanyables | Raonament LLM sobre l'anterior | **UI** |
| **ACT** | Indexació instantània a Bing/Yandex/Naver/Seznam/Yep | Protocol IndexNow | API |
| **ACT** | Estat d'indexació per URL, sota demanda | URL Inspection API (lectura) | API |
| **ACT** | Recomanacions on-page / de contingut (aprovades per una persona) | Motor d'estratègia | API |
| **LEARN** | Mesurar el resultat real, ajustar l'estratègia, repetir el bucle | Retroalimentació de GSC + GA4 | API |

No implementat, malgrat el que deien versions anteriors d'aquesta taula: **Core Web Vitals** no
es mesuren, el **monitoratge i les alertes** de l'estat d'indexació no existeixen (la comprovació és una
única crida sota demanda, sense programador), i **SerpApi** té un camp de configuració però cap
adaptador. Seguiment a [docs/PLAN.md](./docs/PLAN.md).

## El cervell de l'estratègia

El principal diferenciador. Donat un lloc, classifica la situació i s'adapta:

- **Lloc nou, sense autoritat** → geolocal + cua llarga de baixa dificultat (guanyable en setmanes).
- **Lloc amb molt de trànsit** → defensar posicions + expandir-se a termes competitius.
- **E-commerce** → intenció transaccional, optimització de productes/categories.
- **SaaS / blog** → embut informatiu + clústers d'autoritat temàtica.

Ordena les paraules clau no per volum brut, sinó per **`intenció × volum ÷ dificultat`** en relació amb *la teva autoritat actual*.

## Seguretat abans de tot (límits d'autonomia)

Un agent que reescriu sense supervisió el lloc d'un negoci en producció és un risc. AceleraSEO fa servir per defecte **`AUTONOMY_MODE=none`**: *proposa*, tu *aproves*. Els nivells superiors d'autonomia són opcionals i tenen topalls diaris estrictes.

Els registres no contenen secrets: el motor oculta `code`, `state` i qualsevol valor de consulta amb aspecte de token/clau/secret al registre d'accés d'uvicorn (p. ex., el callback OAuth de Google mostra `code=[redacted]`), i els errors de l'intercanvi OAuth registren només el tipus d'error.

## Arquitectura

Hexagonal (ports i adaptadors). Consulta [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

- `apps/engine` — motor d'estratègia en Python (FastAPI) + adaptadors
- `apps/dashboard` — interfície en Next.js
- `docs/` — arquitectura, ADR, recerca sobre els límits de les API

## Inici ràpid

Requereix Docker. **No calen claus d'API per provar-ho**: el cervell de l'estratègia recorre a un
mode sense claus i tot i així produeix un pla complet.

```bash
git clone https://github.com/Pep190272/AceleraSEO.git
cd AceleraSEO
cp .env.example .env          # API keys can stay empty to run keyless
# Required: a shared token for the engine's write and paid endpoints (503 without it).
python -c "import secrets; print('ENGINE_API_TOKEN=' + secrets.token_hex(32))" >> .env
docker compose up             # engine → http://localhost:8000  (API docs at /docs)
```

Per obtenir també el tauler:

```bash
docker compose -f docker-compose.demo.yml up --build
# dashboard → http://localhost:3000   (reads ENGINE_API_TOKEN from .env; refuses to start without it)
```

Obre http://localhost:3000, ves a **Strategy**, enganxa unes quantes paraules clau i obtindràs un
pla prioritzat. Atura'l amb `docker compose down` (o `docker compose -f docker-compose.demo.yml down`).

Aquesta pila és la configuració de **demo compartida** (`DEMO_MODE=true` a
`docker-compose.demo.yml`): funciona sense claus, la pestanya **Settings** és de només lectura, i
connectar Google o executar una recol·lecció SENSE es rebutja. Només `ENGINE_API_TOKEN` es llegeix
de `.env`; cap altra clau no arriba al motor.

### La teva pròpia instància, amb el tauler

Per fer servir les teves claus i el teu compte de Google, executa el motor des de `docker-compose.yml` (llegeix
`.env`) i el tauler amb Node.js 22:

```bash
docker compose up -d                                   # engine → http://localhost:8000
cd apps/dashboard
npm install
# the dashboard needs the same token as the engine (ENGINE_URL defaults to http://localhost:8000)
echo "ENGINE_API_TOKEN=<the value in ../../.env>" > .env.local
npm run dev                                            # dashboard → http://localhost:3000
```

Després afegeix les teves claus d'API des de la pestanya **Settings**, sense editar fitxers, i connecta Google
des d'allà.

Què t'aporta cada clau opcional i què continua funcionant sense ella:
[docs/API-LIMITS.md](./docs/API-LIMITS.md).

## Estat

**En desenvolupament actiu.** El motor implementa el bucle complet Sense → Decide → Act → Learn;
el tauler exposa actualment Decide (Strategy), l'anàlisi de competidors, l'auditoria
tècnica, la connexió amb Google i l'execució d'una recol·lecció SENSE (Settings), i què posiciona i
què està caient, amb les conversions de la pàgina principal de cada consulta (Rankings). ACT i LEARN
són accessibles per l'API mentre es construeixen les seves pantalles.

### Fonts de conversió

SENSE llegeix les conversions per pàgina de destinació d'una única font, triada a Settings → Conversions
(`conversions_source`):

| Valor | Llegeix de | Necessita |
|---|---|---|
| `ga4` | Esdeveniments clau de GA4 | `ga4_property_id` i la connexió amb Google |
| `wordpress` | L'endpoint propi del lloc (font pròpia, sense galetes) | `wp_conversions_url` i `wp_conversions_key` |
| `none` | Res; les conversions s'ometen | |

Si es deixa buit, equival a `ga4` quan hi ha un ID de propietat de GA4 configurat i a `none` en cas contrari, de manera que les
instal·lacions existents continuen funcionant. El contracte de l'endpoint és a
[docs/plans/first-party-conversions.md](./docs/plans/first-party-conversions.md).

Cada recol·lecció desa els seus recomptes per ruta i tipus a `conversion_signals` (els totals de GA4 amb el
tipus `ga4_key_event`). `GET /sense/rankings` afegeix `conversions` a cada fila: les
conversions de la pàgina principal de la consulta (la que té més clics a la finestra) a l'última recol·lecció,
o `null` quan la font és `none` o encara no s'ha recol·lectat res. Les conversions pertanyen
a les pàgines, no a les consultes, de manera que les consultes que arriben a la mateixa pàgina mostren el mateix recompte.

- Estat honest, per fita: [docs/ROADMAP.md](./docs/ROADMAP.md)
- Què es construeix a continuació, i en quin ordre: [docs/PLAN.md](./docs/PLAN.md)

## Llicència

MIT — consulta [LICENSE](./LICENSE).
