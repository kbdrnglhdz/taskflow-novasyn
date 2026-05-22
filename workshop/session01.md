
# 🧠 Sesión 1: Fundamentos – Instalación, configuración, comandos estáticos y modo Plan

---

## 🎓 Teoría (30 minutos)

### Diapositiva 1: ¿Qué es OpenCode?
OpenCode es un **agente de código abierto** que funciona como un asistente autónomo dentro de tu terminal. A diferencia de un simple autocompletado o chat, OpenCode puede leer archivos, escribir código, ejecutar comandos en tu sistema y responder preguntas sobre tu código base. Está disponible como interfaz basada en terminal (TUI), aplicación de escritorio o extensión IDE. Para usarlo, necesitarás un emulador de terminal moderno y claves de API de los proveedores de LLM que quieras utilizar.

**Documentación oficial:** [Introducción a OpenCode](https://opencode.ai/docs/es/)

---

### Diapositiva 2: Herramientas de OpenCode (básicas y de solo lectura)

OpenCode proporciona un conjunto de herramientas que el LLM puede usar. En el modo Plan (y en el modo Build) están disponibles todas, pero las siguientes **no modifican archivos** y son ideales para explorar y analizar el código sin riesgos:

| Herramienta | Función | Ejemplo de uso por la IA |
|-------------|---------|--------------------------|
| `read` | Lee archivos completos o rangos de líneas | `read("src/App.tsx", 100, 150)` |
| `glob` | Busca archivos por patrón | `glob("**/*.test.ts")` |
| `grep` | Busca contenido con expresiones regulares | `grep("function.*useEffect", "src/")` |
| `list` | Lista el contenido de un directorio | `list("src/components")` |
| `webfetch` | Obtiene contenido de una URL | `webfetch("https://api.example.com/doc")` |
| `websearch` | Busca en internet | Solo disponible con el proveedor **OpenCode Zen** o definiendo `OPENCODE_ENABLE_EXA=true` |

Todas estas herramientas están permitidas por defecto (`allow`) y no requieren confirmación adicional.

> **Nota:** Otras herramientas como `write`, `edit`, `bash` o `skill` las veremos en sesiones posteriores. La comunidad recomienda empezar en modo **plan** para familiarizarse con el flujo y solo después pasar al modo **build** para realizar cambios.

**Documentación oficial:** [Herramientas de OpenCode](https://opencode.ai/docs/es/tools/)

---

### Diapositiva 3: Modo Plan vs. Build

OpenCode incluye dos agentes primarios integrados: **Build** y **Plan**. Puedes cambiar entre ellos con la tecla **Tab** y un indicador en la esquina inferior derecha te mostrará cuál está activo.

| Modo  | Lee archivos | Escribe/ejecuta sin permiso | Cuándo usarlo |
| ----- | ------------ | --------------------------- | ------------- |
| **Plan**  | Sí           | No (pregunta)               | Analizar, planificar, revisar seguridad o aprender sin miedo. Todas las ediciones de archivo y comandos bash están configurados como `ask` |
| **Build** | Sí           | Sí (por defecto)            | Tareas rutinarias, correcciones rápidas, cuando confías en el agente. Es el agente primario por defecto con todas las herramientas habilitadas |

Ambos modos usan las mismas herramientas, pero el modo **Plan** está diseñado para que el LLM analice el código y sugiera cambios sin realizar modificaciones reales en tu código base. El modo **Build** actúa con plena capacidad de modificación.

**Documentación oficial:** [Agentes - Modos Plan y Build](https://opencode.ai/docs/es/agents/)

---

### Diapositiva 4: Instalación de OpenCode

La forma más sencilla de instalar OpenCode es mediante el script de instalación. Abre una terminal y ejecuta:

```bash
curl -fsSL https://opencode.ai/install | bash
```

Opcionalmente, puedes instalarlo con los siguientes métodos:

- **Node.js**: `npm install -g opencode-ai`
- **Homebrew (macOS/Linux)**: `brew install anomalyco/tap/opencode`
- **Arch Linux**: `paru -S opencode-bin`
- **Windows** (recomendado usar WSL): `npm install -g opencode-ai` o mediante Chocolatey (`choco install opencode`)

Verifica que la instalación se haya completado correctamente con:

```bash
opencode --version
```

**Documentación oficial:** [Guía de instalación](https://opencode.ai/docs/es/#instalar)

---

### Diapositiva 5: Configuración de proveedor (API key)

OpenCode necesita una clave de API para funcionar. Para el taller, recomendamos usar [OpenCode Zen](https://opencode.ai/docs/zen), una selección de modelos probados y verificados por el equipo de OpenCode.

**Pasos para configurar:**

1. Ejecuta `opencode` para abrir la TUI.
2. Dentro de la TUI, escribe el comando `/connect` y selecciona **OpenCode Zen** (o el proveedor de tu preferencia).
3. Sigue las instrucciones en pantalla: dirígete a la URL proporcionada, inicia sesión, agrega tus datos de facturación si es necesario y copia tu clave de API.
4. Pega la clave de API en la TUI cuando se te solicite.

Las claves se guardan en `~/.local/share/opencode/auth.json` y no se comparten. Para probar que todo funciona, puedes pedir algo sencillo como `Hola, responde solo "OK"`.

**Documentación oficial:** [Configuración de proveedores](https://opencode.ai/docs/es/#configuración)

---

### Diapositiva 6: Archivo `AGENTS.md` y el comando `/init`

El archivo `AGENTS.md` contiene instrucciones personalizadas que se incluirán en el contexto del LLM para guiar su comportamiento en tu proyecto específico. Puedes crearlo manualmente o mediante el comando `/init`.

**`/init`**: Ejecútalo dentro de la TUI para que OpenCode analice tu proyecto (package.json, README, estructura de directorios) y genere un archivo `AGENTS.md` en la raíz con reglas específicas del proyecto. Si ya existe, intentará actualizarlo.

**Ubicaciones y prioridad**:
- **Reglas de proyecto**: `AGENTS.md` en la raíz del proyecto (se versiona en Git y se comparte con el equipo).
- **Reglas globales**: `~/.config/opencode/AGENTS.md` (se aplica a todas tus sesiones, no se comparte).
- **Compatibilidad con Claude Code**: si tienes `CLAUDE.md`, OpenCode también lo leerá como alternativa.

**Ejemplo de `AGENTS.md`**:
```markdown
# TaskFlow Workshop

- TypeScript monorepo con Express backend y React frontend.
- Preferimos composición de hooks frente a HOCs.
- Los tests están en `__tests__` junto a cada archivo.
```

**Documentación oficial:** [Reglas y AGENTS.md](https://opencode.ai/docs/es/rules/)

---

### Diapositiva 7: Comandos personalizados (estáticos)

Los **comandos personalizados** son atajos a prompts largos o repetitivos. Se suman a los comandos integrados como `/init`, `/undo`, `/redo`, `/share` o `/help`.

**Estructura de un comando** (archivo `.opencode/commands/nombre.md`):

```markdown
---
description: Breve descripción de lo que hace el comando
agent: build          # opcional: agente que lo ejecutará
model: provider/model # opcional: modelo específico
---

El prompt que se enviará al LLM. Puedes incluir referencias a archivos usando @.
```

**Ubicaciones permitidas**:
- **Globales**: `~/.config/opencode/commands/`
- **Por proyecto**: `.opencode/commands/` (recomendado para compartir en equipo)

El nombre del archivo Markdown (sin la extensión) se convierte en el nombre del comando. Por ejemplo, `diagnose.md` permite ejecutarlo escribiendo `/diagnose` en la TUI.

En esta sesión crearemos dos comandos estáticos:
- `/diagnose`: ejecuta análisis de calidad del proyecto.
- `/explain`: explica la arquitectura usando `AGENTS.md`.

**Documentación oficial:** [Comandos personalizados](https://opencode.ai/docs/es/commands/)

---

### Diapositiva 8: Configuración básica de `opencode.json`

OpenCode se puede configurar mediante un archivo JSON o JSONC (JSON con comentarios). Puedes ubicarlo en:
- **Global**: `~/.config/opencode/opencode.json`
- **Proyecto**: `opencode.json` en la raíz del proyecto

**Parámetros iniciales recomendados**:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "autoupdate": true,
  "permission": {
    "*": "allow"
  }
}
```

- **`model`**: define el modelo por defecto (formato `proveedor/modelo`).
- **`autoupdate`**: puede ser `true` (actualiza automáticamente), `false` o `"notify"`.
- **`permission`**: controla qué acciones requieren aprobación. Por defecto, todas las herramientas están permitidas (`allow`), excepto `doom_loop` y `external_directory` que son `ask`.

**Documentación oficial:** [Configuración de OpenCode](https://opencode.ai/docs/es/config/)

---

## 🧪 Ejercicios

**Instrucciones iniciales (mostrar en pantalla):**  
> Sigue los pasos en orden. Si un paso ya lo hiciste (ej: instalación), revísalo rápidamente y continúa.

### Bloque 0: Instalación y configuración de OpenCode (20 min)

**Paso 0.1 – Instalar OpenCode (si no está instalado)**  
*Copia y pega en tu terminal:*  
```bash
curl -fsSL https://opencode.ai/install | bash
```
*Cierra y vuelve a abrir la terminal, o ejecuta:*  
```bash
source ~/.bashrc   # si usas bash
source ~/.zshrc    # si usas zsh
```
*Verifica la instalación:*  
```bash
opencode --version
```
*Debe mostrar una versión (ej: 0.6.0).*

**Paso 0.2 – Configurar API key**  
*Ejecuta:*  
```bash
opencode
```
*Dentro del TUI, escribe:*  
```
/connect
```
*Elige un proveedor (recomendado: OpenCode Zen).*  
*Sigue las instrucciones en pantalla para obtener tu API key y pégala.*  
*Prueba que funciona pidiendo algo sencillo:*  
```
Hola, responde solo "OK"
```
*Si responde, estás listo. Sal del TUI con `/exit`.*

**Paso 0.3 – Clonar el proyecto de ejemplo**  
```bash
git clone https://github.com/kbdrnglhdz/taskflow-workshop.git
cd taskflow-workshop
```
*Instalar dependencias (opcional, pero ayuda a que `/diagnose` funcione mejor):*  
```bash
npm install
```

---

### Bloque 1: Inicializar `AGENTS.md` (5 min)

*Dentro del TUI (ejecuta `opencode` estando en la carpeta del proyecto):*  
```
/init
```
*Responde a las preguntas (elige TypeScript, Express, React cuando pregunte).*  
**Documentación oficial:** [Reglas y AGENTS.md](https://opencode.ai/docs/es/rules/)

---

### Bloque 2: Crear directorio de comandos (2 min)

*Sal del TUI (`/exit`) y ejecuta en la terminal:*  
```bash
mkdir -p .opencode/commands
```

---

### Bloque 3: Crear comando `/diagnose` con VS Code (5 min)

*Desde la terminal, abre VS Code:*  
```bash
code .
```
*Crea el archivo `.opencode/commands/diagnose.md` y pega este contenido:*  
```markdown
---
description: Ejecuta análisis rápido de calidad del proyecto
---
Ejecuta `npm run lint` y `npm run type-check` usando la herramienta bash.
Si fallan, muestra los errores y sugiere correcciones priorizadas.
Si pasan, resume la salud del proyecto.
```
*Guarda el archivo.*  
**Documentación oficial:** [Estructura de comandos](https://opencode.ai/docs/es/commands/#crear-archivos-de-comando)

---

### Bloque 4: Crear comando `/explain` con VS Code (5 min)

*Crea el archivo `.opencode/commands/explain.md` y pega este contenido:*  
```markdown
---
description: Explica la arquitectura del proyecto usando AGENTS.md
---
Lee el archivo AGENTS.md (si no existe, ejecuta /init primero).
Explica la estructura del proyecto, tecnologías usadas y convenciones.
Si no hay AGENTS.md, sugiere crearlo con /init.
```
*Guarda el archivo.*

---

### Bloque 5: Ejercicio guiado dentro del TUI (1h 15 min)

*Vuelve a abrir OpenCode:*  
```bash
opencode
```
*Copia y pega cada bloque de instrucciones en el chat:*

**Bloque 5.1 – Verificar AGENTS.md:**  
```
Ejecuta /explain. ¿Qué información te da?
```

**Bloque 5.2 – Modo Build vs Plan:**  
```
1. Asegúrate de estar en modo Build (abajo a la derecha debe decir "Build"). Si dice "Plan", presiona Tab.
2. Ejecuta /diagnose.
3. Observa cómo la IA intenta ejecutar `npm run lint` y `npm run type-check`. Si fallan, te mostrará errores.
```

**Bloque 5.3 – Cambiar a modo Plan:**  
```
1. Presiona Tab hasta que abajo a la derecha diga "Plan".
2. Ejecuta /diagnose nuevamente.
3. Ahora la IA te pedirá permiso antes de ejecutar cualquier comando bash. Responde "reject" o "deny" para ver que no se ejecuta.
4. Comprueba que la IA solo analiza sin modificar nada.
```

**Bloque 5.4 – Usar /undo (opcional):**  
```
1. Vuelve a modo Build (Tab).
2. Pídele a la IA: "Agrega un comentario al principio de App.tsx que diga '// Sesión 1'".
3. Si no te gustó, escribe /undo. Verás cómo revierte el cambio.
```

---

### Bloque 6: Verificación final (10 min)

- [ ] ¿`opencode --version` muestra una versión reciente (>=0.5)?
- [ ] ¿Ejecutaste `/connect` y pegaste una API key válida?
- [ ] ¿Existe el archivo `AGENTS.md` en la raíz del proyecto?
- [ ] ¿Existen `.opencode/commands/diagnose.md` y `explain.md`?
- [ ] ¿El comando `/diagnose` produce algún error (aunque sea esperable)? ✅
- [ ] ¿El modo Plan evita ejecutar bash sin permiso? ✅
