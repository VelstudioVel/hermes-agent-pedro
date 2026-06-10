# Configuración del Sistema

Configuración no-secreta de `~/.hermes/config.yaml` (valores en texto plano).

## Modelo Principal

```yaml
model:
  default: deepseek-v4-pro
  provider: deepseek
  base_url: https://api.deepseek.com/v1
```

## Agente

```yaml
agent:
  max_turns: 90
  gateway_timeout: 1800        # 30 min
  restart_drain_timeout: 180    # 3 min
  api_max_retries: 3
  tool_use_enforcement: auto
  task_completion_guidance: true
  environment_probe: true
```

## Terminal

```yaml
terminal:
  backend: local
  cwd: .
  timeout: 300
  persistent_shell: true
  docker_image: nikolaik/python-nodejs:python3.11-nodejs20
  container_cpu: 1
  container_memory: 5120       # MB
  container_disk: 51200         # MB
  container_persistent: true
```

## Compresión de Contexto

```yaml
compression:
  enabled: true
  threshold: 0.5               # Comprimir al 50% de uso de contexto
  target_ratio: 0.2            # Reducir al 20%
  protect_last_n: 20           # Proteger últimos 20 mensajes
```

## Display

```yaml
display:
  personality: kawaii
  show_reasoning: false
  streaming: false
  show_cost: false
  skin: default
  language: en
  tui_status_indicator: kaomoji
  tool_progress: all
```

## Voz (TTS/STT)

```yaml
stt:
  enabled: true
  provider: local               # faster-whisper
  local:
    model: base

tts:
  provider: edge                # Microsoft Edge TTS (gratuito)
  edge:
    voice: en-US-AriaNeural
```

## Memoria

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200
  user_char_limit: 1375
```

## Delegación

```yaml
delegation:
  max_iterations: 50
  child_timeout_seconds: 600    # 10 min
  max_concurrent_children: 3
  max_spawn_depth: 1           # Sin anidamiento
  orchestrator_enabled: true
```

## Skills

```yaml
skills:
  template_vars: true
  inline_shell: false
  guard_agent_created: false
```

## Curator (mantenimiento de skills)

```yaml
curator:
  enabled: true
  interval_hours: 168           # Semanal
  stale_after_days: 30
  archive_after_days: 90
```

## Seguridad

```yaml
security:
  redact_secrets: true          # Enmascarar API keys en output
  tirith_enabled: true          # Escaneo de seguridad
  tirith_fail_open: true
  allow_lazy_installs: true
```

## Aprobaciones

```yaml
approvals:
  mode: manual                  # Pedir confirmación para comandos destructivos
  cron_mode: deny               # Denegar automáticamente en cron
```

## Cron

```yaml
cron:
  wrap_response: true
```

## Kanban

```yaml
kanban:
  dispatch_in_gateway: true
  dispatch_interval_seconds: 60
  failure_limit: 2
  auto_decompose: true
```

## Gateway

```yaml
gateway:
  strict: false
  trust_recent_files: true
  trust_recent_files_seconds: 600
```

## Sesiones

```yaml
sessions:
  retention_days: 90
  write_json_snapshots: false
```

## Plataformas de Mensajería

- **Telegram:** reacciones desactivadas, streaming activado
- **Discord:** require_mention, auto_thread, reactions
- **Slack:** require_mention
- **WhatsApp, Matrix, Mattermost, Signal:** sin configuraciones específicas

## MCP Servers

```yaml
mcp_servers:
  clickup:
    url: https://mcp.clickup.com/mcp
    enabled: true
  seranking:
    url: https://api.seranking.com/mcp
    timeout: 180
    enabled: true
```

## Plugins

- `google_meet` — Integración con Google Meet

## LSP

```yaml
lsp:
  enabled: true
  wait_mode: document
  wait_timeout: 5.0
```
