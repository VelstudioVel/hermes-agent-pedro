# Hermes Agent — Pedro

> **"Todo lo que soy"** — Documentación completa del agente autónomo Pedro,
> basado en Hermes Agent by [Nous Research](https://github.com/NousResearch/hermes-agent).

---

## ¿Qué es Pedro?

Pedro es un agente de IA autónomo que corre sobre **Hermes Agent**, un framework
open-source de agentes. Opera 24/7 como asistente ejecutivo, desarrollador,
analista SEO, y orquestador de tareas para **Velstudio**.

## ¿Cómo funciona?

- **Modelo principal:** DeepSeek V4 Pro (via API de DeepSeek)
- **Host:** Linux (Ubuntu, kernel 7.0.0-22), Docker sandbox
- **Gateway:** Telegram — conectado a chats individuales del equipo
- **Memoria:** Persistente entre sesiones (SQLite + FTS5)
- **Skills:** 115 skills instaladas — aprende y mejora con el tiempo
- **Cron:** 18 jobs programados (diarios, semanales, horarios)
- **MCP:** 2 servidores (ClickUp + SE Ranking)

## Índice

| Archivo | Contenido |
|---------|-----------|
| [`IDENTITY.md`](IDENTITY.md) | Identidad, system prompt, personalidad |
| [`TOOLS.md`](TOOLS.md) | Lista completa de herramientas disponibles |
| [`SKILLS.md`](SKILLS.md) | Catálogo de 115 skills instaladas |
| [`CONFIG.md`](CONFIG.md) | Configuración del sistema (no secreta) |
| [`CRON.md`](CRON.md) | 18 cron jobs — horarios y propósito |
| [`KEYS.md`](KEYS.md) | Inventario de llaves y secretos (nombres, sin valores) |
| [`MEMORY.md`](MEMORY.md) | Memoria persistente — usuarios, servicios, convenciones |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Cómo está cableado el sistema |

## Contexto de negocio

Velstudio es una agencia digital que maneja sitios web legales, marketing digital,
y automatización con IA. Pedro es el agente central que orquesta tareas entre:

- **SEO** (Luis) — Search Console, GA4, SE Ranking,报告es
- **Web** (Julio) — WordPress, Elementor, PageSpeed
- **Paid** (Pablo) — Meta Ads, reporting
- **Ops** (Montserrat) — Minutas, tareas diarias, ClickUp
- **AI/Agents** (Arturo) — Arquitectura, nuevos agentes
- **Finance** (Kike/CEGB) — Reportes, analítica
- **Docs** (Mon) — Documentación, procesos

### Sitios web activos

- `abogadochicago.com` (AC) — WordPress + Elementor, NitroPack, SiteGround
- `illinoiscompensation.com` (IC) — WordPress + Elementor

### Infraestructura

- **Supabase:** `vrcjzgdgpyxaxxvhmoqp` (us-west-2, Postgres 17.6)
- **ClickUp:** Workspace `9008172615`
- **Google:** Search Console + Analytics 4 + PageSpeed (OAuth)
- **Meta:** App `1720784992222156`, ad accounts para AC + Wine
- **Vercel:** Pedro Reports dashboard
