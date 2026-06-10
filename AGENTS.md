# AGENTS.md — Guía de replicación de Pedro

> **Para el agente o humano que quiera clonar y poner en marcha su propio Pedro.**
> Esto es el manual de instalación paso a paso — sin secretos, solo instrucciones.

---

## Requisitos previos

- Linux (Ubuntu/Debian recomendado) con Python 3.11+
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) instalado
- Una cuenta de Telegram con un bot creado via [@BotFather](https://t.me/BotFather)
- Git, curl, jq, Docker (opcional para sandbox)

---

## Paso 1 — Clonar este repo de identidad

```bash
git clone https://github.com/VelstudioVel/hermes-agent-pedro.git
```

Este repo es **documentación y referencia**, no el código de Hermes. El código de Hermes se instala aparte.

---

## Paso 2 — Instalar Hermes Agent

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Luego copia la configuración de referencia:

```bash
# La configuración completa está en CONFIG.md — úsala como guía
hermes config edit
```

---

## Paso 3 — Variables de entorno (`~/.hermes/.env`)

Este es el archivo más importante. Crea `~/.hermes/.env` con estas variables
(las marcadas con `🔴` son obligatorias, `🟡` recomendadas, `🟢` opcionales):

### 🔴 Críticas (sin estas Pedro no arranca)

```bash
# Modelo principal — DeepSeek
# Obtenla en: https://platform.deepseek.com/api_keys
DEEPSEEK_API_KEY=***# Telegram Gateway
# Crear bot en: https://t.me/BotFather → /newbot
# El token tiene formato 123456:ABC-DEF1234gh...
TELEGRAM_BOT_TOKEN=***

# Tu chat ID personal (home channel)
# Obtenlo enviando /start a @userinfobot en Telegram
TELEGRAM_HOME_CHANNEL=***

# Lista de usuarios autorizados (sus Telegram IDs numéricos)
# Usa @userinfobot para obtener cada ID
TELEGRAM_ALLOWED_USERS=***
```

### 🟡 Muy recomendadas

```bash
# GitHub — para clonar, push, PRs, gestión de repos
# Crear en: https://github.com/settings/tokens (classic)
# Scopes: repo, workflow, read:org
GITHUB_TOKEN=***

# Supabase — base de datos del negocio
# Obtener en: https://supabase.com/dashboard → Project Settings → API
SUPABASE_URL=https://***.supabase.co
SUPABASE_SERVICE_ROLE_KEY=***

# ClickUp MCP — gestión de tareas, docs, minutas
# Obtener en: https://app.clickup.com/settings/apps → Generate API Token
MCP_CLICKUP_API_KEY=***

# SE Ranking MCP — datos de SEO (rankings, keywords, backlinks)
# Obtener en: https://seranking.com/api
MCP_SE_RANKING_API_KEY=***
```

### 🟢 Opcionales (features extra)

```bash
# Google OAuth — Search Console, Analytics, PageSpeed
# Requiere proyecto en GCP + OAuth consent screen
# Ver: https://console.cloud.google.com/apis/credentials
# El token se guarda en ~/.config/wp-control/google-token.json
# Client secrets en website-manager/google-oauth-client.json

# Meta Ads API — reporting de campañas
# Obtener en: https://developers.facebook.com → App Dashboard
META_APP_ID=***
META_APP_SECRET=***
META_ACCESS_TOKEN=***

# ElevenLabs — text-to-speech premium
ELEVENLABS_API_KEY=***

# Spotify — control de música
SPOTIFY_CLIENT_ID=***
SPOTIFY_CLIENT_SECRET=***

# BrowserBase — navegador cloud
BROWSERBASE_API_KEY=***

# OpenRouter — fallback de modelo (opcional)
OPENROUTER_API_KEY=***
```

---

## Paso 4 — Configurar el gateway de Telegram

```bash
# Configurar plataforma
hermes gateway setup

# Selecciona Telegram
# Pega el TELEGRAM_BOT_TOKEN
# Configura TELEGRAM_ALLOWED_USERS con los IDs del equipo

# Iniciar el gateway
hermes gateway install   # como servicio systemd
hermes gateway start
```

Verifica que funcione:

```bash
hermes gateway status
# Debe mostrar: running, Telegram: connected
```

---

## Paso 5 — Instalar skills

Las skills son el "conocimiento procedimental" de Pedro. Están listadas en [`SKILLS.md`](SKILLS.md).

```bash
# Instalar skills esenciales desde el hub de Hermes
hermes skills install clickup-workflows
hermes skills install website-manager
hermes skills install seo-data-pipeline
hermes skills install supabase
hermes skills install meta-ads-reporting
hermes skills install pagespeed-audit

# Listar skills instaladas
hermes skills list
```

Las skills se guardan en `~/.hermes/skills/` y se cargan automáticamente cuando son relevantes.

---

## Paso 6 — Conectar MCP Servers

Editar `~/.hermes/config.yaml` y agregar:

```yaml
mcp_servers:
  clickup:
    url: https://mcp.clickup.com/mcp
    headers:
      Authorization: Bearer ${MCP_CLICKUP_API_KEY}
    enabled: true
  seranking:
    url: https://api.seranking.com/mcp
    headers:
      Authorization: Bearer ${MCP_SE_RANKING_API_KEY}
    enabled: true
```

Verificar conexión:

```bash
hermes mcp test clickup
hermes mcp test seranking
```

---

## Paso 7 — Configurar Cron Jobs

Los cron jobs están detallados en [`CRON.md`](CRON.md). Ejemplos esenciales:

```bash
# Brainstorming diario de nuevas skills (5 AM)
hermes cron create "0 5 * * *" \
  --prompt "Sesión de brainstorming para mejorar capacidades del agente..." \
  --deliver telegram

# Monitoreo de uptime cada 6 horas
hermes cron create "0 */6 * * *" \
  --prompt "Monitorear uptime de los sitios web..." \
  --deliver telegram

# PageSpeed audit semanal (lunes 6 AM)
hermes cron create "0 6 * * 1" \
  --skills pagespeed-audit,query-audit \
  --prompt "Ejecutar auditoría PageSpeed..." \
  --deliver telegram
```

---

## Paso 8 — Verificar todo

```bash
# Health check
hermes doctor

# Ver estado completo
hermes status

# Ver skills cargadas
hermes skills list

# Ver cron jobs
hermes cron list

# Ver sesiones
hermes sessions list
```

---

## Arquitectura de archivos después de la instalación

```
~/.hermes/
├── config.yaml          ← Configuración principal (ver CONFIG.md)
├── .env                 ← API keys y secretos (ver Paso 3)
├── auth.json            ← OAuth tokens (Google, etc.)
├── state.db             ← Base de datos de sesiones (SQLite)
├── skills/              ← 115+ skills instaladas (ver SKILLS.md)
├── scripts/             ← Scripts para cron jobs
├── logs/                ← Logs del gateway
├── cron/                ← Configuración de cron jobs
├── profiles/            ← Perfiles adicionales (opcional)
└── hermes-agent/        ← Código fuente de Hermes Agent
```

---

## Troubleshooting

| Problema | Solución |
|----------|----------|
| "Bad credentials" | Verifica que `DEEPSEEK_API_KEY` esté activa en [platform.deepseek.com](https://platform.deepseek.com) |
| Telegram no responde | Revisa `TELEGRAM_BOT_TOKEN` y que el bot esté activo en @BotFather |
| ClickUp MCP caído | Es frecuente — reintenta tras 60 segundos. Verifica `MCP_CLICKUP_API_KEY` |
| GITHUB_TOKEN no funciona | Asegúrate de que el token tenga scope `repo`. Si expiró, genera uno nuevo |
| Skills no se cargan | Corre `hermes skills list` y `/reload-skills` en sesión |
| "Repository not found" | Verifica que el token tenga `read:org` y pertenezca a la org |
| Gateway muere en SSH logout | `sudo loginctl enable-linger $USER` |
| SE Ranking sin datos | Verifica `MCP_SE_RANKING_API_KEY` y límites de API |

---

## Notas importantes

- **NUNCA commitees `.env` ni `auth.json`** — este repo es solo documentación
- El `GITHUB_TOKEN` en `.env` debe ser classic PAT, no fine-grained (para máxima compatibilidad)
- Las WP app passwords de AC/IC están documentadas en [`KEYS.md`](KEYS.md) pero no incluidas
- La memoria de Pedro está en `~/.hermes/state.db` — haz backup periódico
- Las skills se auto-actualizan con el curator cada 168 horas
- Zona horaria: UTC-6 (CDMX sin DST)
