# Memoria Persistente

Resumen de la memoria de Pedro — datos que persisten entre sesiones.
**Información factual y de contexto, no secretos.**

---

## Servicios e Infraestructura

### Supabase
- Proyecto: `vrcjzgdgpyxaxxvhmoqp`, región us-west-2, Postgres 17.6
- Tablas core: `team_members`, `wp_posts`, `leads`, `seo_*`, `reports`
- Pedro Reports dashboard hosteado en Vercel

### Google Cloud
- Proyecto GCP: `pedro-497622`
- OAuth configurado para Search Console, Analytics, Sheets
- Token en `~/.config/wp-control/google-token.json`
- Client secrets en `website-manager/google-oauth-client.json`

### WordPress — AC (abogadochicago.com)
- WP API via curl (NitroPack)
- Usuario: `arturo@vel.mx`
- Cache: SiteGround Dynamic Cache + Memcached (NitroPack insuficiente)
- Fonts: Raleway (body), Bebas Neue (headings)

### WordPress — IC (illinoiscompensation.com)
- WP API via curl
- Usuario: `arturo@vel.mx`

### ClickUp
- Workspace: `9008172615`
- Listas clave: LLMO (`901705050556`), Agentes VEL (`901714125499`), Interno VEL (`901714159713`), Interno Admin (`901704327643`)
- MCP frecuentemente caído — reintentar tras 60s

### Meta Ads
- Pablo Portela (paid): App `1720784992222156`
- Ad accounts: `act_649502455767148` (AC) + `act_608517076824726` (Wine)

---

## Miembros del Equipo

| Nombre | Telegram ID | ClickUp ID | Rol |
|--------|-------------|------------|-----|
| **Arturo Portillo Sánchez** | `8034674230` | `61501399` | AI/Agents Architect. Perfil "dev". Tono técnico y conciso. |
| **Julio Martínez** | `8846230272` | `89116992` | Full-Stack Developer + Supervisor de Agentes. |
| **Montserrat Manuel (Mon)** | `5447379200` | `89190577` | Ops & Client Success. Dueña Daily Vel. Revisa tareas por estatus. Pide citas textuales de transcripts. |
| **Luis Clark** | `1452101128` | `81974682` | SEO Lead. GitHub: upwegomx. WP AC user ID=7, WP IC user ID=6. Decisiones basadas en datos (GSC+SE Ranking). |
| **Pablo Portela** | `8644316383` | `42502167` | Paid Marketing. Meta Ads. |
| **Kike / CEGB** | `8943651645` | `42502165` | Finance & Internal Ops. Analítico, cuestiona metodología. |

---

## Convenciones

### Zona Horaria
- CDMX UTC-6 permanente (sin DST)
- 1:1 con scheduler

### Minutas ClickUp
- **Daily:** `" Daily Vel + LLMO Weekday - MM/DD/YYYY"` (espacio inicial, sufijo +LLMO)
- **Weekly:** `"Weekly - LLMO + Mkt Azul Media - MM/DD"`
- **Tasks:** `[DAILY MM/DD]` / `[WEEKLY MM/DD]`

### Flujo de Tareas Pedro
1. `pending` → `in_progress` → `"in review"` + reviewer + @mention
2. Reviewers: Julio (web/Meta), Luis (SEO), Arturo (AI), Mon (ops/docs NO técnico), Pablo (paid), Kike (finanzas)
3. Pedro SIEMPRE en LLMO
4. Subtareas si derivan de una tarea padre

### Sandbox Docker
- Se resetea entre sesiones
- Al iniciar verificar si `~/website-manager` existe; si no, clonar, recrear `.env`, instalar `psycopg2-binary`
- IP: `178.105.183.82`, Docker: `172.17.0.2`

### SE Ranking
- Key renovada por Luis (completada 06/05)

---

## Reglas de Comunicación

- **Arturo:** Tono técnico y conciso. Chat DM actual.
- **Respuestas:** En español, casual. Reportes con tabla/lista + 2-3 bullets.
- **Kike:** Excluir entradas sin contenido real, mostrar acumulados, ser conciso.
- **Mon:** Citas textuales del transcript, no resúmenes.
- **Arturo asigna tareas verbalmente:** Leer transcript completo, no solo "Próximos Pasos".

## Marketing & Reporting — Memoria Específica

### SEO
- Luis Clark: TG 1452101128, WP AC user ID=7, WP IC user ID=6
- Decisiones basadas en datos (GSC + SE Ranking)
- SE Ranking key renovada por Luis (06/05)
- Pipeline semanal: Lunes 7AM SE Ranking → 7:30AM GSC → 8AM GA4
- SEO Daily Fuel ETL diario a las 6AM

### Meta Ads
- Pablo Portela (paid): App 1720784992222156
- Ad accounts: act_649502455767148 (AC), act_608517076824726 (Wine)
- Full credentials en skill meta-ads-reporting

### Reporting
- Reportes mensuales de 8 secciones para AC y/o IC
- Cubre: tráfico, posicionamiento, conversiones, AI visibility, Core Web Vitals
- Pedro Reports dashboard en Vercel

### Supabase
- Proyecto: vrcjzgdgpyxaxxvhmoqp (us-west-2)
- Tablas core: wp_posts, leads, seo_*, reports
