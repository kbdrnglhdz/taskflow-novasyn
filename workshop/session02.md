
# 🛠️ Sesión 2: Herramientas avanzadas – Comandos con argumentos y subagentes integrados

---

## 🎓 Teoría (30 minutos)

### Diapositiva 1: Comandos con argumentos
Los comandos personalizados pueden recibir parámetros escritos por el usuario después del nombre del comando. OpenCode sustituye estos parámetros en el prompt antes de enviarlo al LLM.

- **Argumentos posicionales:** `$1`, `$2`, `$3` …  
  Se reemplazan por la primera, segunda, tercera palabra del argumento.
- **Argumento completo:** `$ARGUMENTS`  
  Se reemplaza por **todo el texto** que se escribe después del comando (incluyendo espacios y el contenido de `$1`).  
  *Ejemplo:* Si el usuario escribe `/refactor TaskForm --verbose`, entonces `$1` vale `TaskForm` y `$ARGUMENTS` vale `TaskForm --verbose`.

**Uso típico:**  
```markdown
Extrae la lógica de $1 del archivo @App.tsx y crea un componente nuevo.
```
Cuando se invoca `/refactor TaskForm`, el prompt se convierte automáticamente en:  
`Extrae la lógica de TaskForm del archivo @App.tsx y crea un componente nuevo.`

**Documentación oficial:** [Comandos - Argumentos](https://opencode.ai/docs/es/commands/#argumentos)

---

### Diapositiva 2: Subagentes integrados (`@explore` y `@general`)
Los **subagentes** son asistentes especializados con su propio sistema de permisos y herramientas. Se invocan escribiendo `@nombre` al inicio de un mensaje. A diferencia de los comandos (que expanden un prompt en la conversación actual), los subagentes ejecutan una tarea independiente y devuelven un resultado, sin contaminar el historial principal.

| Subagente | Modo      | Herramientas permitidas                                                                 | Cuándo usarlo                                                                      |
| --------- | --------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `@explore`| subagent  | `read`, `glob`, `grep`, `list` (solo lectura)                                           | Análisis rápido, búsqueda de patrones, reconocimiento de código. **Nunca modifica archivos.** |
| `@general`| subagent  | Todas las herramientas: `read`, `write`, `edit`, `bash`, `skill`, `todowrite`, `webfetch`, `question` | Tareas completas que requieren cambios, pero deseas aislarlas del chat principal. |

Ambos están disponibles automáticamente en cualquier instalación de OpenCode.

**Documentación oficial:** [Agentes - Subagentes integrados](https://opencode.ai/docs/es/agents/#integrados)

---

### Diapositiva 3: Diferencia entre subagente y comando (tabla ampliada)

| Concepto    | Invocación | Persistencia                          | Propósito general                                 | Ejemplo                          |
| ----------- | ---------- | ------------------------------------- | ------------------------------------------------- | -------------------------------- |
| **Comando** | `/nombre`  | El prompt se inyecta en la conversación actual | Atajo a un prompt específico (puede tener argumentos) | `/refactor TaskForm`            |
| **Subagente**| `@nombre` | Ejecuta una tarea independiente y devuelve un resultado | Especialista con permisos y herramientas concretas | `@explore Analiza las dependencias` |

Los comandos **no** pueden invocar subagentes directamente, pero el usuario sí puede combinar ambos en un mismo mensaje:  
`@explore ... y luego ejecuta /diagnose` (primero actúa el subagente, después el comando en el chat principal).

**Documentación oficial:** [Comandos](https://opencode.ai/docs/es/commands/) vs [Agentes (subagentes)](https://opencode.ai/docs/es/agents/#subagentes)

---

### Diapositiva 4: Flujo de trabajo recomendado con subagentes
Para refactorizar código sin riesgos, sigue estos pasos:

1. **Analizar sin riesgo** con `@explore` → obtén información sobre dependencias, estructura, etc.  
   *Ejemplo:* `@explore Identifica todas las funciones que manejan el estado 'tasks' en App.tsx`
2. **Planificar** (opcional) – con el agente principal o incluso con `@general` para que proponga un plan detallado.
3. **Ejecutar cambios** usando el agente principal (Build) o un comando como `/refactor`.  
   Si quieres una capa extra de seguridad, cambia a **modo Plan** antes de ejecutar.
4. **Verificar** con `/diagnose` (de la sesión 1) para asegurar que no se haya roto nada.

**Ventaja:** `@explore` te da confianza porque solo lee; `@general` permite hacer cambios sin saturar el chat principal.

**Documentación oficial:** [Herramientas - read, glob, grep](https://opencode.ai/docs/es/tools/#integradas)

---

### Diapositiva 5: Continuidad con la sesión 1
Hoy usaremos los comandos que ya tenemos:
- `/diagnose` para validar que las refactorizaciones no rompen nada.
- `/explain` para recordar la arquitectura definida en `AGENTS.md`.

También usaremos `@explore` antes de refactorizar y `@general` para tareas más complejas (como generar pruebas unitarias). Todo integrado en el mismo proyecto `taskflow-workshop`.

**Documentación oficial:** [Reglas y AGENTS.md](https://opencode.ai/docs/es/rules/)

---

## 🧪 Ejercicios para alumnos

### Bloque 1: Crear comando `/refactor` con argumentos (10 min)

**Paso 1.1 – Abrir VS Code en el proyecto**

```bash
code .
```

**Paso 1.2 – Crear archivo `.opencode/commands/refactor.md`**

Pega el siguiente contenido:

```markdown
---
description: Refactoriza un componente de App.tsx (ej: /refactor TaskForm)
---
Extrae la lógica relacionada con $1 del archivo @App.tsx.
Crea un nuevo archivo src/components/$1.tsx.
Actualiza App.tsx para importar y usar el nuevo componente.
Mantén los tipos y funcionalidad idénticos.
No olvides manejar props y estados correctamente.
```

**Guarda el archivo.**

---

### Bloque 2: Usar `@explore` para analizar antes de refactorizar (15 min)

*Dentro del TUI (`opencode` en la raíz del proyecto):*

**Paso 2.1 – Análisis de dependencias**

Copia y pega este mensaje:

```
@explore Antes de refactorizar App.tsx, identifica todas las funciones que manejan el estado 'tasks' y 'filter'. Lista cada función con su línea de inicio y explica brevemente qué hace.
```

**Paso 2.2 – Guardar el resultado** (opcional, pero útil)

Pídele a la IA que copie el análisis a un archivo:

```
@general Guarda el análisis anterior en un archivo llamado docs/.analysis/tasks-state.md (crea el directorio .analysis si no existe).
```

---

### Bloque 3: Ejecutar refactorizaciones con `/refactor` (45 min)

**Paso 3.1 – Refactorizar TaskForm**

```
/refactor TaskForm
```

*Observa cómo la IA crea `src/components/TaskForm.tsx` y modifica `App.tsx`.*

**Paso 3.2 – Verificar con `/diagnose`**

```
/diagnose
```

*¿Aparecen errores? Puede que falten imports o tipos. Pide a la IA que los corrija:*

```
Corrige los errores que muestra /diagnose relacionados con TaskForm.
```

**Paso 3.3 – Refactorizar TaskFilters**

```
/refactor TaskFilters
```

**Paso 3.4 – Refactorizar TaskItem (manual, sin comando)**

Ahora pide directamente sin usar `/refactor`:

```
Extrae la lógica de cada tarea individual (dentro del map en App.tsx) a un componente TaskItem. Usa el mismo patrón que los anteriores.
```

**Paso 3.5 – Validación final**

```
/diagnose
```

*Si todo está bien, el proyecto debería seguir funcionando (aunque falten estilos, no importa).*

---

### Bloque 4: Usar `@general` para tareas complejas (30 min)

**Paso 4.1 – Generar pruebas unitarias**

```
@general Escribe pruebas unitarias para el nuevo componente TaskItem. Asume que usamos Jest y React Testing Library. Dame el código de las pruebas.
```

**Paso 4.2 – Aplicar las pruebas (si el proyecto tiene testing configurado)**

*Opcional: si el proyecto ya tiene Jest, pide que escriba el archivo:*

```
@general Escribe el archivo src/components/TaskItem.test.tsx con las pruebas que sugeriste.
```

**Paso 4.3 – Preguntar sobre mejores prácticas**

```
@general Basado en el código actual de App.tsx, ¿qué otras refactorizaciones recomendarías para mejorar la mantenibilidad?
```

---

### Bloque 5: Ejercicio integrador (20 min)

*Sin intervención del instructor, los alumnos deben:*

1. Usar `@explore` para identificar otro componente candidato a refactorizar en App.tsx.
2. Crear un nuevo comando `/extract-hook` que extraiga lógica a un custom hook (usando `$1` como nombre del hook).
3. Ejecutarlo y validar con `/diagnose`.

**Solución esperada del comando `/extract-hook`** (pueden crearlo ahora):

```markdown
---
description: Extrae lógica a un custom hook (ej: /extract-hook useTasks)
---
Analiza App.tsx y extrae la lógica relacionada con $1 a un nuevo archivo src/hooks/$1.ts.
El hook debe devolver los valores y funciones necesarios.
Actualiza App.tsx para usar el hook.
```
