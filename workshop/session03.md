
# 🧩 Sesión 3: Skills y subagentes personalizados

---

## 🎓 Teoría (30 minutos)

### Diapositiva 1: ¿Qué es un Skill?
Un **skill** es un conjunto de instrucciones detalladas y reutilizables que se carga bajo demanda mediante la herramienta `skill`. A diferencia de un comando (que es un prompt breve), un skill suele ser más extenso, estructurado y se enfoca en **cómo realizar una tarea** paso a paso. Los skills residen en el directorio `.opencode/skills/` y cada skill debe tener su propia subcarpeta con un archivo `SKILL.md`.

![Skill vs Command](https://drive.google.com/thumbnail?id=1K8GkHtPeE0_UTEvWpOR0bZjC5CVpthLp&sz=w500)

**Estructura física:**
```
.opencode/skills/mi-skill/
└── SKILL.md
```

**¿Cómo se usa un skill?**  
El usuario **no** escribe directamente `skill security-review`. En su lugar, **pide al agente** que utilice el skill, por ejemplo:  
> "Aplica el skill security-review al archivo backend/src/routes/tasks.js".  

El agente entonces invoca internamente la herramienta `skill("security-review")`, que carga el contenido de `SKILL.md` y lo inyecta en el contexto como instrucciones adicionales. A partir de ese momento, el agente sigue esas instrucciones para realizar la tarea.

**Diferencia clave con los comandos:**
- **Comando (`/nombre`):** Atajo a un prompt. Se expande en la conversación actual.
- **Skill (`skill nombre`):** Procedimiento detallado que el agente carga bajo demanda, normalmente para tareas complejas o repetitivas.

**Documentación oficial:** [Herramientas - skill](https://opencode.ai/docs/es/tools/#skill), [Agent Skills](https://opencode.ai/docs/es/skills/) (enlace en la introducción)

---

### Diapositiva 2: Subagentes personalizados
Los subagentes personalizados son asistentes especializados que defines tú mismo. Se almacenan en `.opencode/agents/` con extensión `.md`. Su frontmatter (YAML) permite configurar:

![Subagents](https://drive.google.com/thumbnail?id=1J-vuAeWY4sg0-fBQ5keTewF9hPEBfNET&sz=w500)

- `mode: subagent` (obligatorio para que se invoquen con `@nombre`)
- `description`: breve descripción (aparece en el autocompletado de `@`)
- `tools`: control simplificado de herramientas (`write`, `edit`, `bash`, etc.) con valores `true`, `false`, o `"ask"`
- `permission`: control granular (permite wildcards y reglas más complejas) – **no combinar con `tools`**
- `model`: modelo específico para este subagente
- `temperature`: (0.0-1.0) control de aleatoriedad
- `steps`: máximo de iteraciones del agente
- `hidden`: `true` para que no aparezca en el menú `@`
- `color`: color personalizado en la UI (hex o nombre)
- `prompt`: instrucciones del sistema (puede ser multilínea)

**Ejemplo de subagente solo lectura (correcto):**
```yaml
---
description: Auditor de código enfocado en mantenibilidad
mode: subagent
tools:
  write: false
  edit: false
  bash: true
---
Eres un auditor de código. Analiza en busca de deuda técnica...
```

**Importante:** Si necesitas usar `external_directory` o `doom_loop`, deben ir **dentro de `permission`**, no como claves de primer nivel.  
*Ejemplo correcto:*
```yaml
permission:
  external_directory:
    "~/shared/**": "allow"
  doom_loop: "ask"
```

**Documentación oficial:** [Agentes - Subagentes personalizados](https://opencode.ai/docs/es/agents/#subagentes), [Agentes - Opciones](https://opencode.ai/docs/es/agents/#opciones)

---

### Diapositiva 3: Comparativa rápida (repaso y ampliación)

| Recurso                   | Ubicación                          | Invocación               | Modifica archivos          | Persistencia                      |
| ------------------------- | ---------------------------------- | ------------------------ | -------------------------- | --------------------------------- |
| Comando                   | `.opencode/commands/`              | `/nombre`                | Depende del agente activo  | El prompt se inyecta en el chat   |
| Subagente (integrado)     | (viene con OpenCode)               | `@explore`, `@general`   | Configurable (solo lectura o total) | Tarea independiente, devuelve resultado |
| Subagente (personalizado) | `.opencode/agents/`                | `@nombre`                | Configurable (frontmatter) | Tarea independiente               |
| Skill                     | `.opencode/skills/nombre/SKILL.md` | El agente lo carga con `skill` | No (solo conocimiento)     | Se inyecta en el contexto del agente |

**Documentación oficial:** [Comandos](https://opencode.ai/docs/es/commands/), [Agentes](https://opencode.ai/docs/es/agents/)

---

### Diapositiva 4: Continuidad con sesiones anteriores
- Usaremos `/diagnose` (sesión 1) para verificar que la corrección de la vulnerabilidad no rompe nada.
- Si es necesario, podemos refactorizar con `/refactor` (sesión 2) antes de aplicar el skill.
- El subagente `code-auditor` ayudará a identificar deuda técnica (complementario al skill de seguridad).
- Además, en esta sesión se introduce el **skill** como una forma de encapsular conocimiento experto (seguridad, generación de documentación, etc.) que puede ser reutilizado por cualquier agente.

**Documentación oficial:** [Reglas - AGENTS.md](https://opencode.ai/docs/es/rules/), [Herramientas](https://opencode.ai/docs/es/tools/)

---

### Diapositiva 5: MCP Servers (mención breve)
OpenCode puede integrar herramientas externas mediante el **Model Context Protocol (MCP)**. Aunque no se usa en esta sesión, es bueno saber que se configuran en `opencode.json`:

```json
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "enabled": true
    }
  }
}
```

Los MCP servers añaden herramientas adicionales al agente y se gestionan con `opencode mcp add/list/auth`. Profundizaremos en sesiones avanzadas.

**Documentación oficial:** [Servidores MCP](https://opencode.ai/docs/es/mcp-servers/)

---

## 🧪 Ejercicios

### Bloque 1: Crear skill de seguridad (15 min)

**Paso 1.1 – Abrir VS Code**

```bash
code .
```

**Paso 1.2 – Crear directorio y archivo del skill**

Crea la carpeta `.opencode/skills/security-review/` y dentro el archivo `SKILL.md`.

Pega el siguiente contenido:

```markdown
---
name: security-review
description: Revisa fragmentos de código en busca de vulnerabilidades de seguridad comunes.
---

# Security Review Skill

Eres un experto en seguridad. Dado un fragmento de código, revisa:

1. **Inyección SQL** – Busca concatenación de strings en consultas SQL, falta de parámetros (ej: `"SELECT * FROM users WHERE id = " + userId`).
2. **Datos sensibles** – Contraseñas, tokens, API keys enviados a logs o respuestas HTTP.
3. **Validación de entrada** – Uso de `innerHTML`, `eval()`, falta de escape.
4. **Autenticación/Authorización** – Endpoints que deberían estar protegidos y no lo están.

Devuelve un reporte con:
- Severidad (Alta / Media / Baja)
- Ubicación exacta (archivo:línea aproximada)
- Sugerencia de corrección (con código de ejemplo)

Sé específico y da ejemplos concretos.
```

**Guarda el archivo.**

---

### Bloque 2: Crear subagente `code-auditor` (15 min)

**Paso 2.1 – Crear directorio de agentes (si no existe)**

```bash
mkdir -p .opencode/agents
```

**Paso 2.2 – Crear archivo `.opencode/agents/code-auditor.md`**

Pega el siguiente contenido:

```markdown
---
description: Auditor de código enfocado en mantenibilidad
mode: subagent
tools:
  write: false
  edit: false
  bash: true
---
Eres un auditor de código. Analiza en busca de deuda técnica:

- Componentes o funciones >200 líneas
- Funciones con más de 3 responsabilidades (principio de responsabilidad única)
- Lógica duplicada (mismo código en varios lugares)
- Callbacks hell o promesas sin manejo de error
- Variables globales o efectos secundarios no controlados

Devuelve un informe con:
- Archivo y línea aproximada
- Tipo de problema
- Sugerencia concreta (ej: "extraer a hook", "crear servicio", "usar early return")

No modifiques código, solo analiza.
```

**Guarda el archivo.**

---

### Bloque 3: Aplicar el skill de seguridad (30 min)

**Paso 3.1 – Cargar el skill en el chat**

*Dentro del TUI (`opencode`):*

> **Nota para el alumno:** No se escribe `skill security-review` como un comando. En su lugar, **pídele al agente** que use el skill, por ejemplo:

```
Aplica el skill security-review al archivo backend/src/routes/tasks.js. Concéntrate en el endpoint POST /tasks.
```

*La IA cargará el skill y seguirá sus instrucciones para analizar el código.*

**Paso 3.2 – Verificar que detecta la vulnerabilidad**

*La IA debería detectar la inyección SQL (línea donde se construye la query con concatenación).*

**Paso 3.3 – Guardar el reporte**

Pídele que guarde el reporte en un archivo:

```
Guarda el reporte de seguridad en docs/.reports/security-review.md (crea el directorio .reports primero).
```

*(Si la IA no puede crear directorios, hazlo manualmente: `mkdir -p .reports`)*

---

### Bloque 4: Corregir la vulnerabilidad (45 min)

**Paso 4.1 – Pedir la corrección (con permiso)**

```
Basado en el reporte, corrige la vulnerabilidad de SQL injection en backend/src/routes/tasks.js usando consultas parametrizadas. Antes de aplicar cambios, muéstrame el plan.
```

**Paso 4.2 – Revisar el plan y aprobar**

*Si el plan es correcto, dile:*

```
Aplica la corrección.
```

**Paso 4.3 – Verificar con `/diagnose`**

```
/diagnose
```

*Puede que aparezcan errores si la corrección afectó otros lugares. Pide que los arregle:*

```
Corrige cualquier error relacionado con la consulta SQL que haya quedado.
```

**Paso 4.4 – Verificar de nuevo**

Repite `/diagnose` hasta que no haya errores críticos.

---

### Bloque 5: Usar el subagente `@code-auditor` (30 min)

**Paso 5.1 – Invocar al auditor**

```
@code-auditor Analiza App.tsx y backend/src/routes/tasks.js. Identifica deuda técnica.
```

**Paso 5.2 – Revisar el informe**

*El subagente devolverá un listado de problemas (tamaño de componentes, lógica duplicada, etc.).*

**Paso 5.3 – Pedir refactorizaciones basadas en el informe**

```
Basado en el informe del auditor, refactoriza App.tsx para reducir la duplicación de lógica (si la hay). Usa /refactor si es necesario.
```

*Los alumnos pueden usar `/refactor` para extraer componentes adicionales.*

**Paso 5.4 – Validar nuevamente**

```
/diagnose
```

---

### Bloque 6: Ejercicio integrador (20 min)

*Sin ayuda del instructor, los alumnos deben:*

1. Crear un nuevo skill llamado `doc-generator` que genere documentación en markdown para una función o componente dado.
2. Usar `@code-auditor` para identificar una función compleja en `backend/src/routes/tasks.js`.
3. Aplicar el skill `doc-generator` a esa función y guardar la documentación en `docs/`.

**Solución esperada del skill `doc-generator`** (pueden crearlo ahora):

```markdown
---
name: doc-generator
description: Genera documentación técnica para funciones a partir de su código fuente.
---

# Doc Generator Skill

Eres un documentador técnico. Dado un archivo y un nombre de función:

1. Explica qué hace la función, sus parámetros y retorno.
2. Describe posibles excepciones o efectos secundarios.
3. Escribe un ejemplo de uso en código.
4. Devuelve el resultado en formato markdown listo para guardar.

No modifiques el código fuente, solo genera documentación.
```

*Los alumnos pueden cargarlo pidiendo: "Aplica el skill doc-generator a la función createTask en backend/src/routes/tasks.js".*
