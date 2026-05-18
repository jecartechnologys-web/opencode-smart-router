# Quick Start - OpenCode Smart Router

## Instalación en 3 pasos

### 1. Copiar configuración de agents

**Windows:**
```powershell
copy opencode.json.example %APPDATA%\opencode\opencode.json
```

**macOS/Linux:**
```bash
cp opencode.json.example ~/.config/opencode/opencode.json
```

### 2. Copiar el skill

```bash
mkdir -p ~/.config/opencode/skills/model-switcher
cp SKILL.md ~/.config/opencode/skills/model-switcher/SKILL.md
```

### 3. Reiniciar OpenCode

Cierra y abre OpenCode nuevamente.

## Verificar instalación

Para verificar que todo está instalado correctamente:

1. Abrir OpenCode
2. Escribir: `/agent cheap-chat`
3. Debe cambiar al agent de chat simple

## Probando el sistema

### Test 1: Chat simple
```
> Hola, qué es un closure en Python?
```
Debería responder con Qwen3.5 Plus (modelo barato).

### Test 2: Programación
```
> Crea un componente React para un botón
```
Debería usar DeepSeek V4 Pro (modelo para código).

### Test 3: Análisis
```
> Analiza este texto...
```
Debería usar Kimi K2.6.

## Solución de problemas

### El agent no cambia
- Verifica que la configuración está en la ruta correcta
- Reinicia OpenCode completamente

### El skill no funciona
- Asegúrate de que el archivo se llama exactamente `SKILL.md`
- La carpeta debe ser `model-switcher`

## Personalización

### Cambiar modelo default
Edita `opencode.json` y cambia el valor de `model`:

```json
"model": "opencode-go/deepseek-v4-pro"  // tu default
```

### Agregar nuevos agents
Agrega más agents en la sección `agent` de `opencode.json`.

### Modificar reglas del skill
Edita `SKILL.md` para cambiar los triggers y modelos.

## Próximos pasos

- Lee [SYSTEM.md](SYSTEM.md) para entender cómo funciona
- Lee [ARCHITECTURE.md](ARCHITECTURE.md) para detalles técnicos
- Contribuye en GitHub