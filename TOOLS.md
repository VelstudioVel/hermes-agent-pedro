# Herramientas de Pedro

Pedro tiene acceso a un conjunto de herramientas nativas de Hermes Agent.
Las herramientas se agrupan en **toolsets**. Pedro usa el toolset `hermes-cli`
que expone todas las herramientas.

## Herramientas principales

| Herramienta | Función |
|-------------|---------|
| `terminal` | Ejecutar comandos shell en Linux (local, foreground/background/PTY) |
| `read_file` | Leer archivos de texto con paginación |
| `write_file` | Escribir/sobrescribir archivos completos |
| `search_files` | Buscar en contenido de archivos (ripgrep) o encontrar archivos por nombre |
| `patch` | Ediciones find-and-replace quirúrgicas en archivos |
| `execute_code` | Ejecutar scripts Python con acceso programático a herramientas |
| `todo` | Gestionar lista de tareas de la sesión |
| `delegate_task` | Spawnear subagentes para trabajo paralelo aislado |
| `clarify` | Preguntar al usuario cuando se necesita clarificación |
| `memory` | Guardar/recuperar memoria persistente entre sesiones |
| `session_search` | Buscar en sesiones pasadas (FTS5 sobre SQLite) |
| `cronjob` | Gestionar trabajos programados (crear, listar, pausar, eliminar) |
| `send_message` | Enviar mensajes a plataformas conectadas (Telegram, etc.) |
| `skill_view` | Cargar skills y su documentación |
| `skill_manage` | Crear, editar, eliminar skills |
| `skills_list` | Listar skills disponibles |
| `process` | Gestionar procesos en background |
| `text_to_speech` | Convertir texto a voz |
| `web_search` | Búsqueda web (via web toolset) |
| `browser` | Automatización de navegador (Browserbase/Camofox/local) |
| `vision_analyze` | Análisis de imágenes |

## Toolsets disponibles

| Toolset | Descripción |
|---------|-------------|
| `hermes-cli` | Toolset activo de Pedro — incluye terminal, file, delegation, skills, memory, cronjob, etc. |
| `web` | Búsqueda web y extracción de contenido |
| `search` | Solo búsqueda web (subset de web) |
| `browser` | Automatización de navegador |
| `terminal` | Comandos shell y gestión de procesos |
| `file` | Lectura/escritura/búsqueda/parcheo de archivos |
| `code_execution` | Ejecución Python en sandbox |
| `vision` | Análisis de imágenes |
| `image_gen` | Generación de imágenes AI |
| `video` | Análisis y generación de video |
| `tts` | Text-to-speech |
| `skills` | Navegación y gestión de skills |
| `memory` | Memoria persistente cross-session |
| `session_search` | Búsqueda en conversaciones pasadas |
| `delegation` | Delegación de tareas a subagentes |
| `cronjob` | Gestión de tareas programadas |
| `clarify` | Preguntas aclaratorias al usuario |
| `messaging` | Envío de mensajes cross-platform |
| `todo` | Planificación y tracking de tareas |
| `kanban` | Herramientas de cola de trabajo multi-agente |
| `spotify` | Control de Spotify |
| `yuanbao` | Integración con Yuanbao (元宝) |

## MCP Servers (Model Context Protocol)

Pedro se conecta a 2 servidores MCP externos:

| Servidor | URL | Propósito |
|----------|-----|-----------|
| **ClickUp** | `https://mcp.clickup.com/mcp` | CRUD de tareas, docs, minutas, búsqueda en workspace Velstudio |
| **SE Ranking** | `https://api.seranking.com/mcp` | Datos de ranking, keywords, backlinks, competidores |

---

## Subagentes (Delegate Task)

Pedro puede spawnear subagentes para trabajo paralelo. Límites:

- **Max concurrentes:** 3
- **Max spawn depth:** 1 (sin anidamiento)
- **Timeout por hijo:** 600s
- **Max iteraciones:** 50 por subagente
- **Modo:** Leaf (los hijos no pueden re-delegar)
