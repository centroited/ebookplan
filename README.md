# EbookPlan

**Autor:** Dr. Gerardo Ch. Chinguel (ITED)

EbookPlan es un agente editorial que te guía paso a paso en la creación de un eBook: desde la idea inicial hasta los capítulos redactados, con citas en APA 7ma edición. Funciona en Gemini, Claude, ChatGPT y Kimi.

## Qué hace

Trabaja en tres fases y avanza solo cuando apruebas cada una:

1. **Diagnóstico:** lector, problema, solución, propuesta de valor, avatar, tendencias de mercado y libros similares.
2. **Propuesta, índice y portada:** título, propuesta editorial, índice con feedback crítico y prompt de portada.
3. **Redacción:** un capítulo por vez, sección por sección, con citas APA 7, humanización de cada sección y lista de referencias.

Al empezar te pregunta:

- **¿Desde un PDF o desde cero?** Con un PDF, todas las fases se basan en ese documento. Desde cero, el agente te hace las preguntas iniciales.
- **¿Tienes material de apoyo?** Es opcional. En Gemini puedes adjuntar tu cuaderno (Notebook); en las demás plataformas, los archivos de tu Proyecto.

> El cuaderno (Notebook) solo se puede conectar si instalas el agente en Gemini.

## Estructura

```
.
├── README.md
└── ited-ebookplan/          ← carpeta del agente (la que se instala)
    ├── SKILL.md             ← identidad, flujo y reglas
    └── references/
        ├── fase1-diagnostico.md
        ├── fase2-indice.md
        ├── fase3-redaccion.md
        └── humanizacion.md
```

## Instalación

Primero descarga este repositorio (botón **Code → Download ZIP**) y descomprímelo. Lo que se instala es la carpeta interior `ited-ebookplan/`, no la carpeta completa del repositorio.

### Gemini

1. Entra en [gemini.google.com](https://gemini.google.com).
2. Abre **Customize** (si no lo ves, está en **More**) y luego **Skills**.
3. Pulsa **Create → Upload** y elige la carpeta `ited-ebookplan/`.
4. Revisa la skill y pulsa **Create**.

Las skills en Gemini están disponibles por ahora para cuentas personales de mayores de 18 años, en la web y en la app de Mac.

### Claude

Sube la carpeta `ited-ebookplan/` como skill. Si tu versión de Claude pide un archivo, comprime esa carpeta en un ZIP y súbelo.

### ChatGPT y Kimi

1. Crea un **Proyecto**.
2. Pega el contenido de `ited-ebookplan/SKILL.md` en las instrucciones del Proyecto.
3. Sube los cuatro archivos de `ited-ebookplan/references/` a los archivos del Proyecto.
4. Añade también tu material de apoyo, si lo tienes.

## Uso

1. Inicia un chat. En Gemini o Claude, escribe `/` y elige `ited-ebookplan`. En ChatGPT o Kimi, abre un chat dentro del Proyecto.
2. Saluda o cuenta la idea de tu eBook.
3. Responde si partes de un PDF o desde cero, y adjunta tu material si lo tienes.
4. Revisa y aprueba cada fase.

En la Fase 3, si partes desde cero, eliges redactar con apuntes o una síntesis de NotebookLM, o con búsqueda web.

## Reglas editoriales

- No inventa fuentes, citas, autores, estadísticas ni referencias. Si falta una fuente, la marca como pendiente.
- Cita en APA 7ma edición desde el esquema de cada capítulo (PASO 3.C).
- No redacta capítulos antes de que apruebes el esquema.
- Humaniza cada sección antes de entregar el texto final.
- Usa 1000 palabras por capítulo si no indicas otra longitud.
- No vuelve a preguntar datos que ya diste.

## Actualizar el agente

Después de editar los archivos, vuelve a subir la carpeta `ited-ebookplan/`. En Gemini, usa **Replace skill** en el menú de la skill.
