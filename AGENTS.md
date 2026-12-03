# AGENTS.md — avoqado-consumer-app

## 🔴 Verificación pesada: por `avq-verify`, nunca a mano

**Van SIEMPRE por el script, sin importar cuánto tarden:** `./gradlew` (cualquier tarea que
compile), `xcodebuild`, `tsc` / `npm run build`, y cualquier corrida de jest/vitest de más de un
archivo. **Van a pelo:** lint, formato, UN archivo de test, y lo que no reserve memoria en serio.

Esto NO contradice "un compile de un solo proyecto se corre siempre, aunque la máquina esté
saturada": aquello decide **si** verificas (siempre sí), esto decide **cómo** lo lanzas —
haciendo fila en vez de encimarte. Se lanza desde el root del workspace:

```bash
cd /Users/amieva/Documents/Programming/Avoqado
./scripts/avq-verify.sh avoqado-consumer-app <comando>
```

Hace fila: un trabajo pesado a la vez en esta Mac, que corre con ~20 sesiones de IA encima y vive
con el swap al límite. Este repo corre en **los dos lados y compara** (no tiene CI en GitHub, así que nadie más contradiría al Alienware) — periodo de prueba hasta el 2026-09-01. Si dice `DIFIEREN` o `INCONCLUSO`, **ningún resultado vale**: investiga y ajusta la regla.

Detalle completo: `Avoqado/CLAUDE.md`, sección "Verificación repartida".


Punto de entrada para agentes que leen `AGENTS.md` (Codex, Gemini CLI, etc.).

**La fuente de verdad es [`CLAUDE.md`](./CLAUDE.md)** de este repo, más el `CLAUDE.md` del workspace
(`../CLAUDE.md`) para las reglas cross-repo: orden de deploy, nunca romper contratos de API, permisos
espejeados por nombre exacto, tier de pago + activación, y MCP en sync. Léelos antes de tocar código.

Ahí también están las reglas de entorno (varias sesiones de IA editan en paralelo: nunca
`git reset --hard` / `git checkout .` / `git clean` / `git stash`, commitea por rutas explícitas) y
cuándo verificar según la carga de la máquina.

## 🔴 Antes de construir: tier + activación (dos decisiones, no una)

- **Tier** ("¿lo pagó?") y **activación** ("¿lo quiere prendido?") son ejes DISTINTOS: se componen con AND.
- Un switch se justifica **solo** si puedes nombrar dos clientes reales que quieran lo contrario. Si no, es
  comportamiento core y va **sin** toggle — la app no se construye por toggles.
- El switch canónico vive en `avoqado-web-dashboard`. 🔴 **Nunca solo un `UPDATE` en Postgres.**
- El default ON/OFF lo decides tú midiendo el riesgo; pregunta al founder solo si toca dinero, fiscal,
  permisos, stock o algo irreversible (ahí el default es OFF).
- 🔴 **Apagado se VE y se EXPLICA** — nunca desaparecer en silencio.

En este repo: la app solo **lee** el estado del venue; si una capacidad está apagada, dilo —
no la escondas en silencio.

Regla completa: `avoqado-server/.claude/rules/feature-gating.md`.

## 🔴 Cómo hablarle al founder

Regla completa en `~/.claude/CLAUDE.md` (aplica a todos sus proyectos) y en
`Avoqado/.claude/rules/como-hablarle-al-founder.md`.

- **Cuando le pidas una opinión o le hagas una pregunta: explícale FÁCIL.** Analogías antes que
  jerga, y **diagrama** (`mcp__visualize__show_widget`) siempre que sean dos caminos, dos
  mecanismos, un flujo o un antes/después. Una pregunta a la vez, opciones cortas, la consecuencia
  de cada una en una línea.
- **Las respuestas largas están bien** — le sirve que razones y no adivines.
- 🔴 **SIEMPRE cierra con 2-3 líneas en lenguaje llano**: qué pasó, qué significa para él, y qué
  necesitas de él. Sin ese cierre, el contenido puede ser correcto y aun así no llegarle.

