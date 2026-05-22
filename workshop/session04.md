
# 🔌 Sesión 4: Agentes primarios personalizados y comandos con inyección bash

---

## 🎓 Teoría (30 minutos)

### Diapositiva 1: Inyección de comandos bash en comandos personalizados
Dentro de un **archivo de comando** (`.opencode/commands/*.md`), puedes ejecutar un comando del sistema y usar su salida estándar como parte del prompt. La sintaxis es:

``!`comando` ``

- El comando se ejecuta **en el momento en que escribes el comando** en el TUI (no cuando la IA lo decide).
- La salida estándar (stdout) se captura y se inserta como texto en el prompt.
- El stderr se descarta a menos que lo redirijas: ``!`npm run test 2>&1` ``.
- **No funciona en el chat libre**, solo dentro de archivos de comandos.

**Ejemplo práctico:**
```markdown
---
description: Muestra el estado de git
---
Estado actual del repositorio:
!`git status --porcelain`
```

Cuando escribes `/git-status`, OpenCode ejecuta `git status --porcelain` y el prompt resultante contiene la salida del comando.

**Limitaciones:**
- El comando se ejecuta en el directorio de trabajo del proyecto.
- No se puede usar la salida para controlar el flujo de forma condicional (solo se inyecta como texto).
- Para comandos que requieren interacción, fallarán; usa redirecciones para silenciar errores.

**Documentación oficial:** [Comandos - Inyección de shell](https://opencode.ai/docs/es/commands/#salida-de-shell)

---

### Diapositiva 2: Agentes primarios personalizados (`mode: primary`)
Hasta ahora usábamos los dos agentes primarios incluidos: **Build** y **Plan**. Podemos crear nuestros propios agentes primarios con `mode: primary`.

**Características:**
- Se almacenan en `.opencode/agents/` con extensión `.md`.
- El frontmatter puede incluir: `description`, `mode: primary`, `tools` (o `permission`), `model`, `temperature`, `steps`, `hidden`, `color`, `prompt`.
- Se cambia entre ellos con la tecla **Tab** (o `ctrl+x` + `p` / `n` para anterior/siguiente).
- El indicador en la esquina inferior derecha del TUI muestra el agente activo.
- El historial de la conversación se mantiene; solo cambia el sistema de instrucciones y permisos para las siguientes interacciones.

**Diferencia clave con subagentes:**
- **Agente primario:** permanece activo hasta que cambies a otro. Es como tener un "rol" que adoptas durante la conversación.
- **Subagente (`mode: subagent`):** se invoca con `@`, ejecuta una tarea independiente y devuelve un resultado; no persiste.

**Ejemplo de agente primario `tester`:**
```yaml
---
description: Agente especializado en escribir tests automáticos
mode: primary
permission:
  write: ask
  edit: ask
  bash: ask
---
Eres un ingeniero de testing...
```

**Documentación oficial:** [Agentes - Agentes primarios](https://opencode.ai/docs/es/agents/#agentes-primarios)

---

### Diapositiva 3: Permisos granulares (repaso y profundización)
En `opencode.json` o en el frontmatter de un agente, puedes usar la sintaxis de objeto para controlar acciones específicas:

```json
{
  "permission": {
    "*": "ask",                           // todo pide permiso por defecto
    "bash": {
      "*": "ask",
      "git status *": "allow",            // permite git status
      "rm -rf *": "deny"                  // bloquea rm -rf
    },
    "edit": {
      "*": "deny",
      "src/**/*.test.ts": "allow"         // solo permite editar tests
    },
    "external_directory": {
      "~/backup/**": "allow"
    },
    "doom_loop": "ask"                    // cuando la IA repite la misma llamada 3 veces
  }
}
```

**Reglas de evaluación:** Se evalúan por coincidencia de patrones (`*` y `?`), y **la última regla que coincide gana**. Por eso el orden importa.

**Permisos disponibles:** `read`, `edit`, `glob`, `grep`, `list`, `bash`, `task`, `skill`, `lsp`, `question`, `webfetch`, `websearch`, `codesearch`, `external_directory`, `doom_loop`.

**Diferencia entre `tools` y `permission` en un agente:**
- `tools`: sintaxis simplificada (`write: false`, `edit: ask`). Útil para casos comunes.
- `permission`: sintaxis granular con wildcards. **No combines ambos en la misma definición de agente.**

**Documentación oficial:** [Permisos - Reglas granulares](https://opencode.ai/docs/es/permissions/#reglas-granulares-sintaxis-de-objeto)

---

### Diapositiva 4: Otras herramientas relevantes (mención)
- **`apply_patch`**: permite aplicar parches unificados a archivos. Controlada por el permiso `edit`.
- **`lsp` (experimental)**: interactúa con servidores LSP para obtener inteligencia de código (definiciones, referencias, etc.). Se habilita con `OPENCODE_EXPERIMENTAL_LSP_TOOL=true`.
- **`question`**: permite que la IA haga preguntas al usuario. Por defecto `allow`. Si se pone `deny`, la IA no podrá pedir aclaraciones.
- **`doom_loop`**: se activa cuando la IA repite la misma llamada a una herramienta tres veces seguidas. Por defecto `ask`.

**Documentación oficial:** [Herramientas - apply_patch, lsp, question](https://opencode.ai/docs/es/tools/#integradas), [Permisos - doome_loop](https://opencode.ai/docs/es/permissions/#permisos-disponibles)

---

### Diapositiva 5: Continuidad con sesiones anteriores
- Usaremos `/diagnose` y `/refactor` (sesiones 1 y 2).
- Usaremos `@code-auditor` (sesión 3) para evaluar deuda técnica antes de testear.
- El agente `tester` nos ayudará a generar tests para el código que ya refactorizamos.
- El comando `/coverage-report` usará inyección bash para ejecutar los tests de cobertura y analizar la salida.

**Documentación oficial:** [Comandos - Inyección de shell](https://opencode.ai/docs/es/commands/#salida-de-shell), [Agentes - Primarios](https://opencode.ai/docs/es/agents/#agentes-primarios)

---

## 🧪 Ejercicios

### Bloque 1: Crear comando con inyección bash `/coverage-report` (15 min)

**Paso 1.1 – Abrir VS Code**

```bash
code .
```

**Paso 1.2 – Crear archivo `.opencode/commands/coverage-report.md`**

Pega el siguiente contenido:

```markdown
---
description: Genera informe de cobertura de tests
---
Basado en la salida de:
!`npm run test:coverage -- --silent 2>/dev/null || echo "No coverage script found. Asegúrate de tener Jest o Vitest configurado."`

Analiza qué líneas o módulos no están cubiertos.
Sugiere un plan con 3 acciones concretas para aumentar la cobertura.
```

**Guarda el archivo.**

---

### Bloque 2: Crear agente primario `tester` (15 min)

**Paso 2.1 – Crear archivo `.opencode/agents/tester.md`**

Pega el siguiente contenido:

```markdown
---
description: Agente especializado en escribir tests automáticos
mode: primary
permission:
  write: ask
  edit: ask
  bash: ask
---
Eres un ingeniero de testing. Tu única misión es escribir tests.

Para cualquier archivo que se te pida:
- Usa Jest o Vitest (detecta cuál usa el proyecto).
- Cubre casos normales, bordes y errores.
- Si es un componente React, usa Testing Library.
- Asegura que los tests sean independientes y rápidos.

Pide permiso antes de crear o modificar cualquier archivo.
Al final, sugiere cómo ejecutar los tests.
```

**Guarda el archivo.**

---

### Bloque 3: Probar el comando `/coverage-report` (10 min)

*Dentro del TUI (`opencode`):*

```
/coverage-report
```

*La IA ejecutará el comando y analizará la salida. Si no hay script de tests, lo indicará.*

**Si el proyecto no tiene script de tests** (lo más probable), pide que lo configure:

```
Configura el proyecto para usar Jest con React. Agrega los scripts necesarios en package.json.
```

*Después de configurar, repite `/coverage-report`.*

---

### Bloque 4: Usar el agente `tester` para generar tests (45 min)

**Paso 4.1 – Cambiar al agente Tester**

Presiona **Tab** hasta que abajo a la derecha aparezca "Tester". Si no aparece, ejecuta `/agent tester` o reinicia OpenCode.

**Paso 4.2 – Generar tests para un componente**

Estando en el agente `tester`, pide:

```
Genera tests para src/components/TaskItem.tsx (asumiendo que existe de la sesión 2).
```

*El agente debería devolver el código de los tests y pedir permiso para escribirlos.*

**Paso 4.3 – Aprobar la creación del archivo de test**

Responde `always` o `once` para que escriba `src/components/TaskItem.test.tsx`.

**Paso 4.4 – Generar tests para el backend**

```
Ahora genera tests para backend/src/routes/tasks.js, específicamente para la función POST (después de la corrección de SQL injection).
```

*El agente creará `backend/src/routes/tasks.test.js`.*

**Paso 4.5 – Volver al agente Build**

Presiona **Tab** hasta ver "Build" (o escribe `/agent build`).

---

### Bloque 5: Verificar mejora de cobertura (20 min)

**Paso 5.1 – Ejecutar tests y ver cobertura**

```
/coverage-report
```

*La IA ejecutará los tests y te dirá la cobertura actual y qué falta.*

**Paso 5.2 – Usar `@code-auditor` para identificar código no testeable**

```
@code-auditor Analiza backend/src/routes/tasks.js para identificar funciones difíciles de testear (efectos secundarios, dependencias externas).
```

**Paso 5.3 – Mejorar la cobertura (opcional)**

Con el agente `tester`, pide que escriba tests adicionales para las funciones o líneas no cubiertas.

---

### Bloque 6: Ejercicio integrador (30 min)

*Sin ayuda del instructor, los alumnos deben:*

1. Crear un nuevo comando `/audit-and-test` que:
   - Ejecute `@code-auditor` sobre un archivo dado (usar `$1` para el archivo).
   - Ejecute `/coverage-report` sobre el mismo archivo.
   - Genere un plan de acción combinando ambos análisis.
2. Ejecutarlo sobre `App.tsx` y `backend/src/routes/tasks.js`.
3. Usar el agente `tester` para implementar las mejoras sugeridas.

**Solución esperada del comando `/audit-and-test`** (pueden crearlo ahora):

```markdown
---
description: Audita y sugiere tests para un archivo (ej: /audit-and-test App.tsx)
---
1. Invoca al subagente @code-auditor para analizar el archivo $1.
2. Ejecuta !`npm run test:coverage -- --silent --testPathPattern=$1 2>/dev/null || echo "No tests found for $1"`.
3. Con base en ambos resultados, sugiere:
   - Refactorizaciones para hacer el código más testeable.
   - Tests específicos a escribir (con ejemplos de código).
4. Pregunta si quiere que el agente tester implemente los tests.
```
