# Pedro — Project Management

> Rama especializada del agente Pedro para gestión de proyectos, tareas, minutas y orquestación del equipo.

## Skills incluidas

### ClickUp & Tareas
- `clickup-workflows` — CRUD completo de ClickUp: tareas, docs, minutas, @mentions
- `delegar-tarea-team` — Delegar tareas al equipo vía ClickUp con ciclo de feedback

### Reuniones
- `teams-meeting-pipeline` — Pipeline de resúmenes de reuniones Microsoft Teams

### Orquestación Multi-Agente
- `kanban-worker` — Workflows y pitfalls para workers Kanban
- `kanban-orchestrator` — Playbook de descomposición para orquestador Kanban

### Documentación & Continuidad
- `session-snapshot` — Guardar resumen de sesión en Supabase
- `obsidian` — Leer/buscar/crear notas en vault de Obsidian

### Automatización
- `autonomous-improvement` — Brainstorming diario de nuevas skills y automatizaciones
- `webhook-subscriptions` — Suscripciones webhook para ejecución por eventos

## Equipo

| Miembro | Rol | ClickUp ID |
|---------|-----|------------|
| Arturo Portillo | AI/Agents Architect | 61501399 |
| Julio Martínez | Full-Stack Dev + Supervisor | 89116992 |
| Montserrat Manuel | Ops & Client Success | 89190577 |
| Luis Clark | SEO Lead | 81974682 |
| Pablo Portela | Paid Marketing | 42502167 |
| Kike / CEGB | Finance & Internal Ops | 42502165 |

## Workspace ClickUp

- **Workspace:** 9008172615
- **Listas:** LLMO (901705050556), Agentes VEL (901714125499), Interno VEL (901714159713), Interno Admin (901704327643)

## Flujo de tareas

```
pending → in_progress → "in review" + reviewer + @mention
```

Reviewers por área:
- Julio → web / Meta
- Luis → SEO
- Arturo → AI / agents
- Mon → ops / docs (NO técnico)
- Pablo → paid marketing
- Kike → finanzas

## Cron Jobs

Ver `CRON.md` para el detalle de los 18 cron jobs programados.

## Configuración

Ver `AGENTS.md` para la guía de instalación completa.
