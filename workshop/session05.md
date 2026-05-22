
# 🚀 Sesión 5: Automatización headless y gobernanza

---

## 🎓 Teoría (30 minutos)

### Diapositiva 1: OpenCode headless (sin interfaz)
Normalmente usamos OpenCode en el TUI (interactivo). También se puede ejecutar en modo **headless** (no interactivo) con `opencode run "prompt"`. Esto es útil para scripts, hooks de Git, pipelines de CI/CD y automatizaciones por lotes.

**Comportamiento:**
- El comando se ejecuta de forma síncrona. La salida se imprime en stdout.
- Si el prompt requiere interacción (por ejemplo, un `question` tool o un permiso `ask`), `opencode run` **fallará** porque no hay interfaz. Para evitarlo, asegúrate de que el agente tenga permisos `allow` o configura `permission` globalmente como `"allow"`.

**Documentación oficial:** [CLI - run](https://opencode.ai/docs/es/cli/#run)

---

### Diapositiva 2: Uso de `opencode run` (opciones importantes)

```bash
opencode run "Explica este código"                     # usa agente por defecto
opencode run --agent tester "Analiza App.tsx"          # especifica agente
opencode run "@code-auditor Analiza App.tsx"           # especifica subagente
opencode run --format json "Analiza el cambio"         # salida JSON
opencode run --continue -s <session-id>                # continuar sesión existente
opencode run --file src/App.tsx "Analiza este archivo" # adjuntar archivo(s)
opencode run --title "Mi análisis" "Prompt"            # asignar título
```

**Opciones destacadas:**
- `--agent`: nombre del agente (primario o subagente) a usar.
- `--format`: `default` (texto plano) o `json` (estructurado, útil para scripts).
- `--continue` / `--session`: continúa una sesión existente (útil para conversaciones largas).
- `--fork`: crea una nueva sesión a partir de la existente.
- `--file` (`-f`): adjunta uno o más archivos al mensaje. Puede repetirse.
- `--share`: comparte la sesión automáticamente (requiere `share: auto` en la configuración).

**Documentación oficial:** [CLI - run](https://opencode.ai/docs/es/cli/#run)

---

### Diapositiva 3: Automatización con Git hooks
Los hooks de Git son scripts que se ejecutan automáticamente en ciertos eventos (pre-commit, post-commit, pre-push, etc.). Podemos usar `opencode run` dentro de un hook para automatizar análisis de calidad.

**Ejemplo de `pre-commit` hook:**
```bash
#!/bin/bash
# .git/hooks/pre-commit
opencode run --agent code-auditor "Analiza los archivos cambiados en 'git diff --cached --name-only'. Si encuentras problemas críticos, responde 'FALLO' y sal con código 1."
if [ $? -ne 0 ]; then
  echo "Auditoría fallida. Commit cancelado."
  exit 1
fi
```

**Consideraciones:**
- El hook debe ser ejecutable (`chmod +x .git/hooks/pre-commit`).
- OpenCode debe estar en el PATH del entorno donde se ejecuta Git.
- La API key debe estar disponible (variable de entorno o archivo de configuración accesible).
- Para evitar interacciones, configura permisos `allow` o usa un agente con solo herramientas de lectura.

**Documentación oficial:** (No hay una sección específica, pero se deduce del uso de CLI y permisos)

---

### Diapositiva 4: Exportar e importar sesiones
Las conversaciones se pueden exportar e importar para auditoría o transferencia.

- `opencode session list` → muestra los IDs de todas las sesiones.
- `opencode export <sessionID>` → exporta la sesión a JSON (stdout).
- `opencode import <file>` → importa una sesión desde un archivo JSON.
- También se puede importar desde una URL de share: `opencode import https://opncd.ai/s/abc123`.

**Ejemplo:**
```bash
opencode session list
opencode export abc123 > sesion.json
opencode import sesion.json
```

**Documentación oficial:** [CLI - export](https://opencode.ai/docs/es/cli/#export), [CLI - import](https://opencode.ai/docs/es/cli/#import)

---

### Diapositiva 5: Compartición de conversaciones (share)
OpenCode permite compartir conversaciones mediante un enlace público. Se configura en `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "share": "manual"      // por defecto, el usuario debe escribir /share
  // "share": "auto"     // comparte automáticamente todas las conversaciones nuevas
  // "share": "disabled" // deshabilita el sharing por completo
}
```

- `manual`: el usuario escribe `/share` para generar un enlace público.
- `auto`: todas las conversaciones nuevas se comparten automáticamente (útil para equipos que quieren transparencia).
- `disabled`: deshabilita la función (recomendado para entornos con datos sensibles).

Los enlaces compartidos son públicos. Para dejar de compartir: `/unshare`. Las conversaciones compartidas se eliminan de los servidores de OpenCode al hacer unshare.

**Documentación oficial:** [Compartir conversaciones](https://opencode.ai/docs/es/share/)

---

### Diapositiva 6: Gobernanza – Compartir configuraciones en el equipo
Toda la personalización que hemos hecho (comandos, agentes, skills, AGENTS.md) vive en:
- `.opencode/` (comandos, agentes, skills, temas)
- `AGENTS.md` (reglas del proyecto)
- `opencode.json` (configuración del proyecto, sin secretos)

Estos archivos son texto plano y se pueden **versionar en Git**. Un nuevo miembro del equipo solo necesita clonar el repositorio, instalar OpenCode y configurar su API key. Todos los comandos y agentes estarán disponibles automáticamente.

**Qué NO versionar:**
- `~/.config/opencode/opencode.json` (configuración global personal)

**Exportación manual (sin Git):**
```bash
tar -czf opencode-config.tar.gz .opencode/ AGENTS.md opencode.json
```

**Importación:**
```bash
tar -xzf opencode-config.tar.gz -C /ruta/del/proyecto
```

**Documentación oficial:** [Config - Ubicaciones](https://opencode.ai/docs/es/config/#ubicaciones), [Rules - Archivo AGENTS.md](https://opencode.ai/docs/es/rules/)

---

### Diapositiva 7: Variables de entorno importantes para automatización

| Variable | Efecto |
|----------|--------|
| `OPENCODE_CONFIG` | Ruta a un archivo de configuración específico. |
| `OPENCODE_CONFIG_DIR` | Directorio de configuración raíz. |
| `OPENCODE_CONFIG_CONTENT` | Inyecta configuración JSON directamente (útil en CI). |
| `OPENCODE_PERMISSION` | Inyecta permisos en JSON (para sobrescribir). |
| `OPENCODE_SERVER_PASSWORD` | Habilita autenticación básica en `opencode serve/web`. |
| `OPENCODE_DISABLE_AUTOUPDATE` | Evita que se comprueben actualizaciones. |
| `OPENCODE_DISABLE_CLAUDE_CODE` | Desactiva la compatibilidad con Claude Code. |
| `OPENCODE_ENABLE_EXA` | Habilita `websearch` con Exa AI. |

**Ejemplo en CI:**
```bash
export OPENCODE_CONFIG_CONTENT='{"permission":{"*":"allow"}}'
opencode run "@code-auditor Analiza el código"
```

**Documentación oficial:** [CLI - Variables de entorno](https://opencode.ai/docs/es/cli/#variables-de-entorno)

---

### Diapositiva 8: Servidor headless y web
OpenCode puede ejecutarse como servidor para ser consumido por otros clientes (API, web, desktop remoto).

**Servidor headless (API):**
```bash
opencode serve --port 4096 --hostname 0.0.0.0 --mdns
```
- `--port`: puerto de escucha.
- `--hostname`: dirección (0.0.0.0 para aceptar conexiones externas).
- `--mdns`: habilita descubrimiento mDNS.
- `--cors`: permite orígenes adicionales.

**Servidor web (con interfaz):**
```bash
opencode web --port 3000
```

**Configuración en `opencode.json`:**
```json
{
  "server": {
    "port": 4096,
    "hostname": "0.0.0.0",
    "mdns": true,
    "cors": ["http://localhost:5173"]
  }
}
```

**Seguridad:** Si usas `--hostname 0.0.0.0`, establece `OPENCODE_SERVER_PASSWORD` para proteger el servidor.

**Documentación oficial:** [CLI - serve](https://opencode.ai/docs/es/cli/#serve), [CLI - web](https://opencode.ai/docs/es/cli/#web), [Config - Servidor](https://opencode.ai/docs/es/config/#servidor)

---

### Diapositiva 9: Plugins (mención)
OpenCode se puede extender mediante **plugins**. Se configuran en `opencode.json`:

```json
{
  "plugin": ["opencode-helicone-session", "@my-org/custom-plugin"]
}
```

Los plugins pueden añadir herramientas, hooks y nuevas integraciones. Se buscan en `.opencode/plugins/` y en `~/.config/opencode/plugins/`. Pueden ser paquetes npm o archivos locales. No se usarán en esta sesión, pero es bueno saber que existen para futuras ampliaciones.

**Documentación oficial:** [Config - Plugins](https://opencode.ai/docs/es/config/#plugins)

---

### Diapositiva 10: Integración continua (CI) con OpenCode
Ejemplo de workflow de GitHub Actions:

```yaml
name: OpenCode Security Review
on: [pull_request]
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install OpenCode
        run: curl -fsSL https://opencode.ai/install | bash
      - name: Run security review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: opencode run --agent security-expert "Revisa el código de este PR en busca de vulnerabilidades. Responde solo 'OK' o 'FALLO'."
```

Requisitos:
- El repositorio debe contener el agente `security-expert` en `.opencode/agents/`.
- La API key se guarda como secreto en GitHub.
- El pipeline fallará si el agente responde "FALLO" (o si `opencode run` devuelve código de error).

**Documentación oficial:** [CLI - run](https://opencode.ai/docs/es/cli/#run)

---

## 🧪 Ejercicios

### Bloque 1: Crear comando `/pre-commit-check` (20 min)

**Paso 1.1 – Abrir VS Code**

```bash
code .
```

**Paso 1.2 – Crear archivo `.opencode/commands/pre-commit-check.md`**

Pega el siguiente contenido:

```markdown
---
description: Ejecuta análisis completo pre-commit (auditoría, seguridad, lint)
---
Realiza los siguientes pasos en orden:

1. Obtén los archivos cambiados respecto a la rama principal (main o master):
   !`git diff --name-only main...HEAD 2>/dev/null || git diff --name-only master...HEAD`

2. Invoca al subagente code-auditor mediante Task tool para analizar esos archivos. Usa `task` con `subagent_type: code-auditor` y pasa los archivos como prompt.

3. Carga el skill security-review y aplícalo a esos archivos.

4. Ejecuta !`npm run lint` (si falla, muestra errores y detén el flujo).

5. Si todo ok, sugiere un mensaje de commit basado en los cambios.

Si algún paso falla, explica el problema y no continúes.
```

**Guarda el archivo.**

---

### Bloque 2: Probar `/pre-commit-check` dentro del TUI (20 min)

**Paso 2.1 – Hacer un cambio pequeño en el código**

*Desde el TUI o la terminal, modifica `App.tsx` (añade un comentario o cambia un texto).*

**Paso 2.2 – Ejecutar el comando**

```
/pre-commit-check
```

*La IA debería listar los archivos cambiados, llamar al auditor, cargar el skill, ejecutar lint y dar un veredicto.*

**Paso 2.3 – Si falla el lint, pedir correcciones**

```
Corrige los errores de lint que mostró /pre-commit-check.
```

*Vuelve a ejecutar `/pre-commit-check` hasta que pase.*

**Paso 2.4 – Hacer commit (la IA puede ejecutar git)**

Si todo está bien, pídele:

```
Ejecuta git commit -m "Mejoras de calidad y seguridad pre-commit"
```

---

### Bloque 3: Automatización headless con `opencode run` (30 min)

**Paso 3.1 – Ejecutar un análisis headless desde la terminal**

*Sal del TUI (`/exit`) y ejecuta:*

```bash
opencode run "@code-auditor Analiza App.tsx y backend/src/routes/tasks.js. Devuelve solo un resumen de los problemas encontrados."
```

*Observa cómo OpenCode responde directamente en la terminal y sale.*

**Paso 3.2 – Ejecutar un prompt con formato JSON**

```bash
opencode run --format json "Resume el archivo AGENTS.md en una frase" | jq '.content'
```

*(Si no tienen `jq`, omitir el pipe)*

**Paso 3.3 – Crear un script de pre-commit real (opcional)**

Crea un archivo `.git/hooks/pre-commit` en la raíz del proyecto:

```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
# Pre-commit hook: unwanted files check + OpenCode code-auditor + lint
# Automatically generated — do not edit directly

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

echo -e "${YELLOW}=== Pre-commit checks ===${NC}"

# 1. Verify OpenCode is installed
if ! command -v opencode &>/dev/null; then
  echo -e "${RED}[FAIL] 'opencode' not found in PATH.${NC}"
  echo "Install from https://opencode.ai"
  exit 1
fi

STAGED=$(git diff --cached --name-only --diff-filter=ACM)

# 2. Block unwanted personal files
UNWANTED=$(echo "$STAGED" | grep -E 'notas\.txt|\.personal|\.log$|\.tmp$|credentials\.' || true)
if [ -n "$UNWANTED" ]; then
  echo -e "${RED}[FAIL] Unwanted files in stage:${NC}"
  echo "$UNWANTED"
  echo "Run: git restore --staged <file> && rm <file>"
  exit 1
fi

# 3. Alert on suspicious comments (prueba/test/debug/TODO/FIXME)
SUSPICIOUS=$(git diff --cached -U0 | grep -E '^\+.*\b(prueba|test|debug|TODO|FIXME)\b' || true)
if [ -n "$SUSPICIOUS" ]; then
  echo -e "${YELLOW}[WARN] Suspicious comments found — please verify:${NC}"
  echo "$SUSPICIOUS"
fi

# 4. Run the OpenCode (code-auditor)
echo "Running OpenCode pre-commit check..."
opencode run "@code-auditor Analiza los archivos cambiados en git diff --cached. Si hay problemas críticos, devuelve error."
if [ $? -ne 0 ]; then
  echo "Pre-commit check failed. Commit aborted."
  exit 1
fi

# 5. Lint
if [ -f frontend/package.json ]; then
  echo -e "${YELLOW}Running linter...${NC}"
  (cd frontend && npm run lint)
  if [ $? -ne 0 ]; then
    echo -e "${RED}[FAIL] Lint errors. Commit aborted.${NC}"
    exit 1
  fi
fi


echo -e "${GREEN}All checks passed.${NC}"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

*Ahora cada vez que intentes hacer commit, OpenCode analizará los cambios.* (Requiere API key configurada).

---

### Bloque 4: Gobernanza – Compartir configuración (20 min)

**Paso 4.1 – Ver el contenido de `.opencode/`**

```bash
ls -la .opencode/
tree .opencode/   # si tienes tree, o `find .opencode`
```

**Paso 4.2 – Exportar la configuración (para compartir)**

```bash
tar -czf opencode-training-config.tar.gz .opencode/
```

**Paso 4.3 – Simular la importación por otro miembro**

*Crea un directorio temporal y extrae:*

```bash
mkdir ../demo-import
cd ../demo-import
tar -xzf ../taskflow-workshop/opencode-training-config.tar.gz
```

*Al abrir OpenCode allí, los comandos y agentes estarán disponibles inmediatamente.*

**Paso 4.4 – Versionar la configuración (opcional)**

Si el proyecto está en Git, los alumnos pueden hacer:

```bash
git add .opencode/ AGENTS.md
git commit -m "Agrega configuración de OpenCode para el equipo"
git push
```

---

### Bloque 5: Ejercicio integrador final (30 min)

**Sin ayuda del instructor, los alumnos deben:**

1. Crear un nuevo comando `/full-review` que:
   - Ejecute `/pre-commit-check` (reutilizando lógica – se puede llamar a otro comando dentro de un comando? No directamente, pero pueden copiar los pasos).
   - Además, ejecute `/coverage-report`.
   - Genere un reporte final en `.reports/full-review.md`.

2. Probar el comando después de hacer un cambio en el código.

3. Exportar la configuración completa y simular que otro desarrollador la importa y ejecuta `/full-review` sin configuración adicional.

**Solución esperada del comando `/full-review`** (pueden crearlo ahora):

```markdown
---
description: Revisión completa: pre-commit + cobertura
---
Realiza los siguientes pasos:

1. Obtén archivos cambiados: !`git diff --name-only main...HEAD`

2. Invoca @code-auditor y el skill security-review sobre esos archivos.

3. Ejecuta !`npm run lint`

4. Ejecuta !`npm run test:coverage -- --silent`

5. Genera un reporte en `docs/.reports/full-review.md` con:
   - Resumen del auditor.
   - Hallazgos de seguridad.
   - Errores de lint (si los hay).
   - Cobertura de tests y sugerencias.
   - Veredicto final (APROBADO / RECHAZADO).

Usa el formato markdown.
```
