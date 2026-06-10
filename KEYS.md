# Inventario de Llaves y Secretos

> **SOLO NOMBRES — sin valores.** Este documento lista todas las llaves, tokens,
> y credenciales que Pedro usa, para que sepas qué existe sin exponer secretos.

---

## Variables de Entorno (`~/.hermes/.env`)

| Variable | Tipo | Propósito |
|----------|------|-----------|
| `DEEPSEEK_API_KEY` | API Key | Modelo principal DeepSeek V4 Pro |
| `TELEGRAM_BOT_TOKEN` | Bot Token | Conexión del gateway a Telegram |
| `TELEGRAM_HOME_CHANNEL` | Chat ID | Canal principal de entrega |
| `TELEGRAM_ALLOWED_USERS` | Lista | Usuarios autorizados en Telegram |
| `MCP_CLICKUP_API_KEY` | API Key | Servidor MCP de ClickUp |
| `MCP_SERANKING_API_KEY` | API Key | Servidor MCP de SE Ranking |
| `BROWSERBASE_ADVANCED_STEALTH` | Flag | Stealth mode para Browserbase |
| `BROWSERBASE_PROXIES` | Config | Configuración de proxies Browserbase |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | Usuario | Dashboard basic auth |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | Password | Dashboard basic auth |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | Secret | Dashboard sesiones |
| `TERMINAL_CONTAINER_CPU` | Config | CPUs para contenedor |
| `TERMINAL_CONTAINER_DISK` | Config | Disco para contenedor |
| `TERMINAL_CONTAINER_MEMORY` | Config | RAM para contenedor |
| `TERMINAL_CONTAINER_PERSISTENT` | Flag | Persistencia de contenedor |
| `BROWSER_INACTIVITY_TIMEOUT` | Config | Timeout de inactividad browser |
| `BROWSER_SESSION_TIMEOUT` | Config | Timeout de sesión browser |
| `IMAGE_TOOLS_DEBUG` | Flag | Debug de herramientas de imagen |
| `MOA_TOOLS_DEBUG` | Flag | Debug de Mixture of Agents |
| `TERMINAL_ENV` | Config | Entorno de terminal |
| `TERMINAL_LIFETIME_SECONDS` | Config | Vida máxima de terminal |
| `TERMINAL_MODAL_IMAGE` | Imagen | Imagen Modal |
| `TERMINAL_TIMEOUT` | Config | Timeout de comandos |
| `VISION_TOOLS_DEBUG` | Flag | Debug de visión |
| `WEB_TOOLS_DEBUG` | Flag | Debug de herramientas web |
| `GITHUB_TOKEN` | Token | Autenticación GitHub API |

## Archivos de Credenciales

| Archivo | Contenido |
|---------|-----------|
| `~/.hermes/auth.json` | OAuth tokens y credential pools |
| `~/.config/wp-control/google-token.json` | Google OAuth (Search Console, Analytics, Sheets) |
| `website-manager/google-oauth-client.json` | Client secrets de Google OAuth |
| `~/.git-credentials` | Credenciales git (HTTPS) |

## Credential Pools

| Pool | Entradas |
|------|----------|
| `deepseek` | 1+ API keys |

## Google OAuth

- **Proyecto GCP:** `pedro-497622`
- **APIs habilitadas:** Search Console, Google Analytics 4, Google Sheets, PageSpeed Insights
- **Token:** `~/.config/wp-control/google-token.json`

## WordPress App Passwords

| Sitio | Usuario | Uso |
|-------|---------|-----|
| `abogadochicago.com` (AC) | `arturo@vel.mx` | WP REST API, Elementor, cache |
| `illinoiscompensation.com` (IC) | `arturo@vel.mx` | WP REST API, Elementor, cache |

## Supabase

- **URL:** `https://vrcjzgdgpyxaxxvhmoqp.supabase.co`
- **Región:** us-west-2
- **Postgres:** 17.6
- **Credenciales:** En variables de entorno del proyecto

## Meta / Facebook

- **App ID:** `1720784992222156`
- **Ad Accounts:** `act_649502455767148` (AC), `act_608517076824726` (Wine)
- **Credenciales:** En skill `meta-ads-reporting`

## ClickUp

- **Workspace ID:** `9008172615`
- **API Key:** Via MCP server ClickUp (`MCP_CLICKUP_API_KEY`)

## SE Ranking

- **API Key:** Via MCP server SE Ranking (`MCP_SERANKING_API_KEY`)

## Spotify

- **Credenciales:** En variables de entorno (skill `spotify`)

## ElevenLabs

- **API Key:** `ELEVENLABS_API_KEY` (TTS)
