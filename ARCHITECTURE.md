# Architecture - OpenCode Smart Router

## Overview

Smart Router is a task-based model selection system for OpenCode Go. It uses a combination of:
- **Skills**: Define rules for model selection
- **Agents**: Provide model configurations
- **Automatic detection**: Analyzes user messages to select the appropriate model

## System Flow

```
User Message → Skill Analysis → Model Selection → Agent Switch → Response
```

## Components

### 1. Skill (SKILL.md)
The skill contains the intelligence:
- **Model catalog**: Complete list of available OpenCode Go models
- **Selection rules**: Trigger patterns for each model
- **Budget strategy**: Guidelines for model distribution
- **Exceptions**: Special cases (projects, preferences)

### 2. Agents (opencode.json)
Agents provide the configuration:
- **cheap-chat**: Qwen3.5 Plus for simple questions
- **code-pro**: DeepSeek V4 Pro for programming
- **analysis**: Kimi K2.6 for document analysis
- **automation**: MiniMax M2.7 for scripts
- **code-review**: Kimi K2.5 for code review
- **search**: DeepSeek V4 Flash for file search

### 3. Integration
The skill and agents work together:
1. Skill detects task type from user message
2. Skill instructs which model to use
3. Agent configuration provides the model endpoint
4. OpenCode switches to the selected model

## Decision Matrix

| Task Type | Detection Triggers | Model Selected | Agent Used |
|------------|-------------------|----------------|-------------|
| Chat simple | "hola", "gracias", "¿qué es...?" | Qwen3.5 Plus | cheap-chat |
| File search | "busca en", "grep", "encuentra" | DeepSeek V4 Flash | search |
| Programming | "crea componente", "código", ".tsx" | DeepSeek V4 Pro | code-pro |
| Automation | "script", "python", "automatiza" | MiniMax M2.7 | automation |
| Analysis | "analiza", "CV", "documento" | Kimi K2.6 | analysis |
| Code review | "review", "refactoriza", "mejora" | Kimi K2.5 | code-review |

## Budget Distribution

The system is designed to maximize the $60/month OpenCode Go budget:

- **80%** → Cheap models (Qwen3.5 Plus, DeepSeek V4 Flash, MiniMax M2.7)
- **15%** → Mid-tier (DeepSeek V4 Pro, Kimi K2.6)
- **5%** → Premium (GLM-5.1 only when needed)

## Model Capabilities

| Model | Context | Reasoning | Best For |
|-------|---------|-----------|----------|
| Qwen3.5 Plus | Standard | Basic | Text, questions |
| DeepSeek V4 Flash | Large | Medium | Search, grep |
| MiniMax M2.7 | Large | Good | Scripts, automation |
| DeepSeek V4 Pro | Large | Strong | Programming |
| Kimi K2.5 | Very large | Strong | Code review |
| Kimi K2.6 | Very large | Very strong | Deep analysis |
| GLM-5.1 | Largest | Excellent | Complex architecture |

## Extension Points

### Adding new models
1. Add model to SKILL.md catalog
2. Create new agent in opencode.json
3. Add selection rules in SKILL.md

### Custom triggers
Edit the triggers section in SKILL.md to customize detection.

### Project-specific rules
Add exceptions for special projects in the skill rules.

## Related Repositories

- [opencode-model-switcher](https://github.com/jecartechnologys-web/opencode-model-switcher) - Skill only
- [opencode-agents](https://github.com/jecartechnologys-web/opencode-agents) - Agents only
- [opencode-smart-router](https://github.com/jecartechnologys-web/opencode-smart-router) - Combined system