# 🎓 Automatización de Estudio con IA

Pipeline de automatización low-code construido en **n8n** que transforma material académico crudo (PDFs y clases grabadas) en apuntes estructurados y podcasts de estudio, entregados automáticamente vía Telegram.

Desarrollado como proyecto final del curso **Diseño e implementación de agentes de IA low code/no code** – MultIALAB, UBA.

---

## 🧠 Problema que resuelve

Como estudiante a distancia de la Licenciatura en Análisis y Gestión de Datos (UNSL), el volumen de material no estructurado —bibliografía densa y grabaciones de clases extensas— genera un cuello de botella en el aprendizaje. Este sistema automatiza el ciclo completo: desde la ingesta del archivo hasta la entrega de contenido optimizado.

---

## ⚙️ Arquitectura del workflow

El flujo se divide en cuatro etapas:

### 1. Triggers por materia
Tres triggers monitorean en tiempo real carpetas INBOX específicas en Google Drive (una por asignatura). Se activan únicamente al detectar un archivo nuevo.

### 2. Procesamiento
Un nodo Switch evalúa el tipo de archivo y ramifica el flujo:

![Triggers y Procesamiento](docs/img/triggers_procesamiento.png)

| Tipo de archivo | Procesamiento |
|---|---|
| 📄 PDF | Descarga binaria → extracción de texto |
| 🎥 Video (MP4) | Transcripción vía API de **Deepgram** (soporta hasta 2 GB) |
| ❓ Otro | Notificación de error por Telegram |

Un nodo de normalización estandariza la salida antes de continuar.

### 3. Agentes de IA (Google Gemini)
Dos agentes procesan el texto en paralelo:
- **Agente 1 → Apunte académico:** resumen ejecutivo, glosario y preguntas de autoevaluación. Guardado en Google Docs (carpeta OUTPUT).
- **Agente 2 → Guión de podcast:** estilo conversacional y dinámico. Procesado por **OpenAI TTS** para generar audio MP3 en alta definición.

### 4. Entrega y archivo

![Agentes IA y Entrega](docs/img/agentes_entrega.png)

- 📨 Notificación vía **Telegram** con el podcast listo y link al apunte.
- 📊 Registro de trazabilidad en Google Sheets (`Estudio_Tracker_2026`): fecha, materia, tipo y links a los recursos generados.
- 🗂️ Material original movido a carpeta ARCHIVE.

---

## 🛠️ Stack tecnológico

| Herramienta | Rol |
|---|---|
| n8n | Orquestador del pipeline |
| Google Drive | Ingesta (INBOX) y almacenamiento (OUTPUT / ARCHIVE) |
| Deepgram API | Transcripción de video a texto |
| Google Gemini | Generación de apuntes y guiones de podcast |
| OpenAI TTS | Síntesis de voz (Text-to-Speech) |
| Google Docs | Almacenamiento del apunte generado |
| Google Sheets | Log de trazabilidad |
| Telegram Bot | Notificaciones y distribución del contenido |

---

## 🧩 Desafíos técnicos resueltos

**Límite de tamaño de OpenAI Whisper (25 MB):** las clases grabadas superan ese límite. La ausencia de FFmpeg en el entorno n8n impidió la conversión local de MP4 a MP3. Solución: migración del módulo de transcripción a **Deepgram**, que soporta archivos de hasta 2 GB (~0.64 USD por clase de 90 min).

**Límite de caracteres de OpenAI TTS (4096):** se implementó una estrategia de Prompt Engineering restrictiva sobre el agente de Gemini para que el guión generado nunca exceda la ventana de contexto permitida.

---

## 📂 Estructura del repositorio

```
n8n-automatizacion-estudio/
├── workflow/
│   └── workflow.json          # Workflow exportado desde n8n
├── docs/
│   ├── project_report.pdf     # Documentación técnica del proyecto
│   └── img/
│       ├── triggers_procesamiento.png
│       └── agentes_entrega.png
└── README.md
```

---

## 🔧 Configuración

Al importar el workflow en n8n, reemplazar los siguientes placeholders:

- `YOUR_FOLDER_AM_INBOX` → URL de tu carpeta INBOX de la materia 1
- `YOUR_FOLDER_ST_INBOX` → URL de tu carpeta INBOX de la materia 2
- `YOUR_FOLDER_DMD_INBOX` → URL de tu carpeta INBOX de la materia 3
- `YOUR_SPREADSHEET_ID` → ID de tu Google Sheets de tracking

---

## 🚀 Casos de uso demostrados

**Caso A – PDF académico:** carga de `IntroducciónAlModeladoDeDatos.pdf` → apunte con resumen, glosario y preguntas de examen + podcast, entregados por Telegram.

**Caso B – Clase grabada:** carga de `LAyGD-ModSim2025-Clase05.mp4` (107 MB) → transcripción vía Deepgram → apunte + episodio de podcast, entregados por Telegram.

**Caso C – Archivo no soportado:** carga de `.jpg` → notificación de error con tipo de archivo detectado.

---

## 🔭 Futuras mejoras

- **Buzón único inteligente:** una sola carpeta INBOX para todas las materias. Un agente de IA detectará automáticamente la asignatura a partir del contenido del archivo, eliminando la necesidad de carpetas separadas y habilitando la escalabilidad a más materias.
- **Flashcards automáticas:** generación de tarjetas de repaso con conceptos clave para facilitar la memorización antes de los exámenes.

---

## 👤 Autor

**Ignacio López Parra**  
Analista de Datos | Estudiante de Licenciatura en Análisis y Gestión de Datos – UNSL  
[LinkedIn](https://linkedin.com/in/lopezparrai) · [GitHub](https://github.com/lopezparrai) · lopezparraignacio@gmail.com
