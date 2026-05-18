# OpenCode Smart Router

Sistema completo de selección automática de modelos para OpenCode Go. Combina skill + agents para máximo ahorro.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenCode](https://img.shields.io/badge/OpenCode-Smart%20Router-blue.svg)](https://opencode.ai)
[![OpenCode Go](https://img.shields.io/badge/OpenCode-Go-green.svg)](https://opencode.ai/go)

## El problema

OpenCode Go ofrece $60 de uso mensual pero muchos usuarios usan un solo modelo para todo. Esto significa:
- Preguntas simples pagan el precio de modelos caros
- El presupuesto se agota rápidamente
- No se aprovechan los modelos económicos para tareas ligeras

## La solución

Smart Router analiza tu tarea y selecciona automáticamente el modelo óptimo:

```
┌─────────────────────────────────────────────────────────────┐
│                     SMART MODEL ROUTER                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Tú → Analiza mensaje → Detecta tipo de tarea             │
│                                 ↓                           │
│                    ┌───────────────────┐                   │
│                    │   MODEL-SWITCHER  │                   │
│                    │      SKILL        │                   │
│                    └─────────┬─────────┘                     │
│                              ↓                             │
│              ┌───────────────┼───────────────┐              │
│              ↓               ↓               ↓              │
│        cheap-chat      code-pro        analysis           │
│        (Agent)         (Agent)         (Agent)            │
│              ↓               ↓               ↓           │
│    Qwen3.5 Plus    DeepSeek V4 Pro    Kimi K2.6           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Instalación

### Paso 1: Copiar configuración de agents

```bash
# Windows
copy opencode.json.example %APPDATA%\opencode\opencode.json

# macOS/Linux
cp opencode.json.example ~/.config/opencode/opencode.json
```

### Paso 2: Copiar el skill

```bash
mkdir -p ~/.config/opencode/skills/model-switcher
cp SKILL.md ~/.config/opencode/skills/model-switcher/SKILL.md
```

### Paso 3: Reiniciar OpenCode

Cierra y abre OpenCode nuevamente.

## Uso automático

Una vez instalado, el sistema funciona transparente:

1. **Pregunta simple**: "Qué es un closure?" → Qwen3.5 Plus (muy barato)
2. **Programación**: "Crea un componente React" → DeepSeek V4 Pro
3. **Análisis**: "Revisa mi CV" → Kimi K2.6
4. **Scripts**: "Automatiza esto con Python" → MiniMax M2.7

## Agents disponibles

| Comando | Agent | Modelo | Uso |
|---------|-------|--------|-----|
| `/agent cheap-chat` | cheap-chat | Qwen3.5 Plus | Preguntas simples |
| `/agent code-pro` | code-pro | DeepSeek V4 Pro | Programación |
| `/agent analysis` | analysis | Kimi K2.6 | Análisis de docs |
| `/agent automation` | automation | MiniMax M2.7 | Scripts |
| `/agent code-review` | code-review | Kimi K2.5 | Code review |
| `/agent search` | search | DeepSeek V4 Flash | Búsqueda |

## Matriz de decisión

| Tipo de mensaje | Agent | Modelo | Ahorro |
|-----------------|-------|--------|--------|
| "hola", "gracias" | cheap-chat | Qwen3.5 Plus | 90% vs DeepSeek V4 Pro |
| "busca en archivos..." | search | DeepSeek V4 Flash | 85% vs DeepSeek V4 Pro |
| "crea componente" | code-pro | DeepSeek V4 Pro | - |
| "script python..." | automation | MiniMax M2.7 | 40% vs DeepSeek V4 Pro |
| "analiza mi CV" | analysis | Kimi K2.6 | 30% vs GLM-5.1 |
| "review de código" | code-review | Kimi K2.5 | 25% vs GLM-5.1 |

## Comparación de costos

| Sin Smart Router | Con Smart Router |
|-----------------|------------------|
| $60/mes mismo modelo | $60/mes modelos optimizados |
| ~100 requests/mes | ~150-200 requests/mes |
| Sin diferenciación | El modelo correcto para cada tarea |

## Estructura

```
opencode-smart-router/
├── opencode.json.example  # Config de agents
├── SKILL.md               # Skill de selección automática
├── SYSTEM.md              # Documentación del sistema
├── ARCHITECTURE.md        # Diagrama y explicación técnica
├── QUICKSTART.md          # Guía de inicio rápido
└── LICENSE
```

## Requisitos

- OpenCode instalado
- Suscripción OpenCode Go (o similar)
- Carpeta de configuración: `~/.config/opencode/`

## Documentación

- [Quick Start](QUICKSTART.md) - Instalación rápida
- [System](SYSTEM.md) - Cómo funciona el sistema
- [Architecture](ARCHITECTURE.md) - Detalles técnicos

## Ver también

- [opencode-model-switcher](https://github.com/jecartechnologys-web/opencode-model-switcher) - Solo el skill
- [opencode-agents](https://github.com/jecartechnologys-web/opencode-agents) - Solo agents

## Contribuir

Las contribuciones son bienvenidas. Por favor lee CONTRIBUTING.md.

## Licencia

MIT License - ver [LICENSE](LICENSE)

## Autor

[jecartechnologys-web](https://github.com/jecartechnologys-web)