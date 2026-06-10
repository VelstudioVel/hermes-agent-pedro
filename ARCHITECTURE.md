# Arquitectura del Sistema

Cómo está cableado Pedro — desde el modelo hasta las integraciones externas.

---

## Diagrama de Alto Nivel

```
┌─────────────────────────────────────────────────────────┐
│                    Telegram Gateway                       │
│  (Recibe mensajes, entrega respuestas, voice notes, etc.) │
└────────────┬────────────────────────────────────────────┘
             │ Webhook / Long Polling
             ▼
┌─────────────────────────────────────────────────────────┐
│                    Hermes Agent Core                      │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ System   │  │ Context  │  │ Tool     │  │ Memory  │ │
│  │ Prompt   │  │ Compress │  │ Dispatch │  │ Store   │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Skills   │  │ Cron     │  │ Delegat. │  │ Session │ │
│  │ Engine   │  │ Scheduler│  │ Spawner  │  │ DB (FTS)│ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
└────────────┬────────────────────────────────────────────┘
             │ API Calls
             ▼
┌─────────────────────────────────────────────────────────┐
│                 DeepSeek API (V4 Pro)                     │
│              https://api.deepseek.com/v1                  │
└─────────────────────────────────────────────────────────┘
```

---

## Stack de Software

| Componente | Tecnología |
|------------|-----------|
| **Framework** | Hermes Agent (Python, open-source by Nous Research) |
| **Modelo** | DeepSeek V4 Pro (API) |
| **Gateway** | Telegram Bot API |
| **Base de datos** | SQLite + FTS5 (sesiones), Supabase Postgres (datos de negocio) |
| **OS** | Linux Ubuntu 7.0.0-22-generic |
| **Python** | 3.11.15 (pyenv), uv como package manager |
| **Container** | Docker (nikolaik/python-nodejs:python3.11-nodejs20) |
| **Shell** | Bash |

---

## Integraciones Externas

```
                          ┌─────────────┐
                          │  DeepSeek   │ ← Modelo principal
                          │  API        │
                          └─────────────┘

┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ ClickUp  │    │SE Ranking│    │ Google   │    │  Meta    │
│   MCP    │    │   MCP    │    │ OAuth    │    │  Ads API │
└────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘
     │               │               │               │
     └───────────┬───┴───────────────┴───────────────┘
                 │
                 ▼
          ┌─────────────┐
          │   Pedro     │
          │  (Hermes)   │
          └──────┬──────┘
                 │
     ┌───────────┼───────────┬───────────┐
     │           │           │           │
     ▼           ▼           ▼           ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│Supabase │ │   WP    │ │  GSC    │ │  GA4    │
│Postgres │ │  REST   │ │  API    │ │  API    │
└─────────┘ └─────────┘ └─────────┘ └─────────┘
     │
     ▼
┌─────────┐
│ Vercel  │ ← Pedro Reports Dashboard
└─────────┘
```

---

## Paths Clave

| Path | Contenido |
|------|-----------|
| `~/.hermes/config.yaml` | Configuración principal (12450 bytes, 567 líneas) |
| `~/.hermes/.env` | Variables de entorno (API keys, tokens) |
| `~/.hermes/skills/` | 115 skills instaladas |
| `~/.hermes/state.db` | Base de datos canónica de sesiones (SQLite + FTS5) |
| `~/.hermes/auth.json` | OAuth tokens y credential pools |
| `~/.hermes/logs/` | Logs del gateway y errores |
| `~/.hermes/scripts/` | Scripts para cron jobs |
| `~/.hermes/cron/` | Configuración de cron jobs |
| `~/.hermes/hermes-agent/` | Código fuente de Hermes Agent |

---

## Ciclo de Vida de una Sesión

1. **Inicio:** El gateway de Telegram recibe un mensaje
2. **Routing:** Se determina si es DM o grupo, se resuelve el usuario
3. **System Prompt:** Se construye con memoria, perfil de usuario, skills, y contexto
4. **Loop:** El modelo responde → herramientas se ejecutan → resultados se envían al modelo
5. **Compresión:** Si el contexto excede el 50%, se comprime al 20%
6. **Entrega:** Respuesta final formateada para Telegram (markdown → formato nativo)
7. **Persistencia:** Sesión guardada en state.db, memoria actualizada si hay cambios

## Límites Operativos

| Límite | Valor |
|--------|-------|
| Max turns por sesión | 90 |
| Timeout de gateway | 30 minutos |
| Timeout por comando terminal | 5 minutos (foreground) |
| Max chars de memoria | 2,200 |
| Max chars de perfil de usuario | 1,375 |
| Max concurrentes delegación | 3 |
| Max iteraciones subagente | 50 |
| Timeout subagente | 10 minutos |
