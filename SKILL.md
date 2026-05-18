---
name: model-switcher
description: Use when user asks to switch models, change model, optimize costs, or wants automatic model selection. Analyzes task type and selects the most cost-effective model from OpenCode Go catalog. Detects programming tasks vs simple questions and switches accordingly.
---

# Model Switcher — Auto-Select para OpenCode Go

Este skill selecciona automáticamente el modelo óptimo basado en el tipo de tarea para maximizar el presupuesto.

## Catálogo de Modelos OpenCode Go

| Modelo | Capacidad | Costo/5h | Mejor para | ID Config |
|--------|-----------|----------|-------------|-----------|
| Qwen3.5 Plus | Baja | Muy bajo | Chat simple, preguntas | `opencode-go/qwen3.5-plus` |
| DeepSeek V4 Flash | Media | Muy bajo | Búsqueda, grep, lectura | `opencode-go/deepseek-v4-flash` |
| MiniMax M2.5 | Baja | Muy bajo | Consultas rápidas | `opencode-go/minimax-m2.5` |
| MiniMax M2.7 | Media | Medio | Scripts Python, automatización | `opencode-go/minimax-m2.7` |
| Qwen3.6 Plus | Media | Medio | Tasks medianas | `opencode-go/qwen3.6-plus` |
| Kimi K2.5 | Alta | Medio-alto | Code review, refactoring | `opencode-go/kimi-k2.5` |
| Kimi K2.6 | Alta | Medio-alto | Análisis documentos, CV | `opencode-go/kimi-k2.6` |
| DeepSeek V4 Pro | Alta | Medio | Programación web, debugging | `opencode-go/deepseek-v4-pro` |
| GLM-5 | Alta | Alto | Proyectos complejos | `opencode-go/glm-5` |
| GLM-5.1 | Muy alta | Muy alto | Arquitectura, enterprise | `opencode-go/glm-5.1` |

## Reglas de Selección Automática

### Tarea: Chat Simple / Preguntas
→ **Modelo:** `opencode-go/qwen3.5-plus`
→ **Trigger:** "¿qué es...?", "explícame", "dime cómo...", "hola", "gracias", dudas generales, "qué opinas"
→ **Razón:** El más barato, suficiente para texto sin lógica compleja

### Tarea: Búsqueda en Archivos / Grep
→ **Modelo:** `opencode-go/deepseek-v4-flash`
→ **Trigger:** "busca en...", "encuentra en...", "grep", "busca la función...", "busca en los archivos", "dame el contenido de"
→ **Razón:** Muy económico para operaciones de lectura

### Tarea: Programación Web (Next.js, TypeScript, React)
→ **Modelo:** `opencode-go/deepseek-v4-pro`
→ **Trigger:** "crea componente", "modifica página", "add feature", "arregla bug en...", "nuevo archivo tsx", ".tsx", ".ts"
→ **Razón:** Mejor para código web

### Tarea: Scripts Python / Automatización
→ **Modelo:** `opencode-go/minimax-m2.7`
→ **Trigger:** "script de...", "automatiza...", "python", "bash", ".py", "n8n"
→ **Razón:** Bueno para lógica, económico para automatización

### Tarea: Análisis de Documentos / CV / Textos Largos
→ **Modelo:** `opencode-go/kimi-k2.6`
→ **Trigger:** "analiza este...", "revisame el...", "CV", "documento", "texto largo", "resumen de"
→ **Razón:** Excelente razonamiento para comprensión profunda

### Tarea: Debugging Complejo
→ **Modelo:** `opencode-go/kimi-k2.6`
→ **Trigger:** "no funciona", "error en...", "debug", "no sé qué pasa", bug que persiste, "arreglar esto no pude"
→ **Razón:** Mejor reasoning para errores complicados

### Tarea: Code Review / Refactoring
→ **Modelo:** `opencode-go/kimi-k2.5`
→ **Trigger:** "review", "refactoriza", "mejora el código", "optimiza", "mejores prácticas"
→ **Razón:** Alta capacidad sin ser el más caro

### Tarea: Proyectos Complejos / Enterprise
→ **Modelo:** `opencode-go/glm-5.1`
→ **Trigger:** "diseña sistema", "arquitectura", "migración grande", proyecto enterprise, "diseño completo"
→ **Razón:** Solo para casos que requieren máxima capacidad

## Excepciones Importantes

**SIEMPRE usar DeepSeek V4 Pro:**
- Proyectos web activos (Next.js, React, Vue, Angular)
- Proyectos con código existente que hay que entender antes de modificar
- Cuando el usuario pregunta por un proyecto específico
- Tareas que involucren múltiples archivos o frameworks

**SIEMPRE preguntar antes de switch si:**
- Usuario pidió explícitamente un modelo
- Sesión está a medio camino de una tarea
- Es debugging crítico y ya tenemos un modelo funcionando
- El switch podría perder contexto importante

## Cómo Aplicar el Switch

Para cambiar el modelo, indica al usuario:
```
El cambio es transparente para ti. Uso [modelo] para esta tarea.
```

No necesitas decir "cambie de modelo". Solo aplica el conocimiento y funciona.

## Presupuesto Estratégico

- **80%** de uso: MiniMax M2.7 + Qwen3.5 Plus + DeepSeek V4 Flash
- **15%** de uso: DeepSeek V4 Pro + Kimi K2.6
- **5%** de uso: GLM-5.1 (solo cuando sea necesario)

## Ejecución

1. Analiza el mensaje del usuario
2. Detecta el tipo de tarea (ver triggers arriba)
3. Verifica excepciones (proyectos específicos, preferencias del usuario)
4. Selecciona el modelo apropiado
5. Aplica transparentemente - el usuario no necesita saber qué modelo usas
6. Si el usuario pregunta, explica brevemente por qué elegiste ese modelo

## Notas de Implementación

- Este skill funciona en conjunto con los agents especializados en opencode.json
- El skill proporciona las REGLAS, los agents proporcionan la CONFIGURACIÓN
- Juntos crean el sistema completo de Smart Model Router