# Cron Jobs

18 trabajos programados que Pedro ejecuta automáticamente.

## Jobs Activos (14)

| Job ID | Nombre | Schedule | Skills | Propósito |
|--------|--------|----------|--------|-----------|
| `873da27e675e` | Brainstorming diario de skills | `0 5 * * *` (5 AM diario) | — | Sesión de brainstorming para proponer nuevas skills, integraciones y automatizaciones |
| `933f9f18bb89` | Reporte semanal de tareas abandonadas | `0 5 * * 1` (Lunes 5 AM) | `clickup-workflows` | Auditar ClickUp por tareas abandonadas y notificar |
| `9726fcda2f7b` | Git sync semanal de skills → GitHub | `0 5 * * 0` (Domingo 5 AM) | — | Sincronizar skills de `~/.hermes/skills/` con repositorio Velstudio en GitHub |
| `e3e0f4d69ac8` | Web health monitor — AC + IC | `0 */6 * * *` (Cada 6h) | — | Monitorear uptime de abogadochicago.com e illinoiscompensation.com |
| `3287a2ed86a9` | Auto-tareas desde Daily Vel | `0 11 * * 1-5` (11 AM Lu-Vi) | — | Leer minutas del Daily Vel y crear tareas faltantes en ClickUp |
| `af3edb1941d0` | PageSpeed Audit Semanal | `0 6 * * 1` (Lunes 6 AM) | `pagespeed-audit`, `query-audit`, `clickup-workflows` | Auditoría completa PageSpeed para AC |
| `6999a0417c4c` | Backlog Groomer | `0 22 * * 0` (Dom 10 PM) | `clickup-workflows` | Triage de backlog de tareas vencidas en ClickUp |
| `fff164c41035` | Cron Health Dashboard | `0 8 * * *` (8 AM diario) | — | Verificar salud de todos los cron jobs, reportar solo si algo falla |
| `07aa30460df0` | SEO Daily Fuel — ETL diario | `0 6 * * *` (6 AM diario) | — | Script: `scripts/seo-daily-fuel.sh` — ETL de datos SEO a Supabase |
| `64276da4c19d` | Seguimiento Aprobación Insights | `0 10 * * *` (10 AM diario) | `delegar-tarea-team` | Seguimiento a tareas de SEO insights en ClickUp |
| `1d3013844c9e` | Pedro — Revisar tareas taggeadas | `every 60m` | `website-manager` | Revisar ClickUp por tareas con tag "pedro" en status "pending"/"open" |

## Jobs con Script (no-agent) (3)

Estos jobs ejecutan scripts shell sin intervención del LLM:

| Job ID | Nombre | Schedule | Script |
|--------|--------|----------|--------|
| `64976797de81` | SEO — SE Ranking collector | `0 7 * * 1` (Lunes 7 AM) | `scripts/collect_seranking.sh` |
| `47825572fd38` | SEO — GSC collector | `30 7 * * 1` (Lunes 7:30 AM) | `scripts/collect_gsc.sh` |
| `a95225e908d7` | SEO — GA4 collector | `0 8 * * 1` (Lunes 8 AM) | `scripts/collect_ga4.sh` |

## Jobs Pausados (4)

| Job ID | Nombre | Pausado desde |
|--------|--------|---------------|
| `b3bcd05c7255` | Polling tareas Pedro pendientes | 2026-06-02 |
| `4023b860cba6` | Detección nuevos miembros Telegram | 2026-06-01 |
| `7b6b762af988` | Check-in bloqueadores cada hora | 2026-06-02 |
| `8cfab31f2fc3` | Monitor Leads AC | 2026-06-05 |

## Pipeline de Datos SEO (Flujo semanal — Lunes)

```
7:00 AM  → SE Ranking collector  (script: collect_seranking.sh)
7:30 AM  → GSC collector          (script: collect_gsc.sh)
8:00 AM  → GA4 collector          (script: collect_ga4.sh)
6:00 AM  → SEO Daily Fuel         (ETL diario a Supabase)
```

## Delivery

Todos los jobs activos entregan resultados a **Telegram** (chat con Arturo: `8034674230`).
