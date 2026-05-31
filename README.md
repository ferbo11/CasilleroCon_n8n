# 🚀 Gestor Inteligente de Materiales de Estudio con Telegram, n8n y Google Drive

Sistema automatizado para organizar, almacenar y consultar materiales de estudio directamente desde Telegram utilizando n8n, Google Drive y Supabase.

## 📋 Características Principales

### 📂 Gestión de Carpetas

* Creación de carpetas desde Telegram mediante comandos.
* Sincronización automática entre Google Drive y Supabase.
* Organización de materiales por categorías o materias.

### 📄 Gestión de Archivos

* Almacenamiento automático de documentos enviados por Telegram.
* Soporte para:

  * PDF
  * DOCX
  * PPTX
  * XLSX
  * TXT
  * Otros formatos compatibles con Telegram y Google Drive.

### 🔎 Consulta de Materiales

* Listado de archivos almacenados en cada carpeta.
* Búsqueda de materiales organizados por categoría.

### 🤖 Automatización

* Procesamiento automático mediante n8n.
* Gestión de archivos sin necesidad de acceder manualmente a Google Drive.
* Base de datos centralizada para el control de carpetas.

---

# 🛠️ Tecnologías Utilizadas

## Automatización

* n8n
* Telegram Bot API

## Almacenamiento

* Google Drive

## Base de Datos

* Supabase

## Infraestructura

* Ubuntu Linux
* Ngrok (para exponer el webhook durante desarrollo)

---

# 📊 Arquitectura del Sistema

```text
Telegram
    │
    ▼
Telegram Trigger (n8n)
    │
    ▼
Switch
 ├── /guardar
 ├── /ver
 ├── /crear
 └── IA Agent (futuro)
    │
    ▼
Google Drive
    │
    ▼
Supabase
```

---

# 🗄️ Base de Datos

## Tabla: configuracion

Permite almacenar la carpeta actualmente seleccionada.

| Campo          | Tipo    |
| -------------- | ------- |
| id             | integer |
| carpeta_actual | text    |

Ejemplo:

| id | carpeta_actual |
| -- | -------------- |
| 1  | IA             |

---

## Tabla: carpeta

Relaciona las carpetas creadas en Google Drive.

| Campo      | Tipo    |
| ---------- | ------- |
| id         | integer |
| nombre     | text    |
| id_carpeta | text    |

Ejemplo:

| id | nombre | id_carpeta                        |
| -- | ------ | --------------------------------- |
| 1  | IA     | 1Yw_MYUJJzBlHmIRXFCDgNYsQ0ONBSRNn |

---

# 🚀 Comandos Disponibles

## Seleccionar carpeta

```bash
/guardar IA
```

Actualiza la tabla `configuracion` para indicar dónde se almacenarán los próximos documentos.

---

## Crear carpeta

```bash
/crear Redes
```

Acciones realizadas:

1. Crea la carpeta en Google Drive.
2. Obtiene el ID generado.
3. Guarda el registro en Supabase.
4. Envía confirmación por Telegram.

---

## Ver contenido

```bash
/ver IA
```

Acciones realizadas:

1. Busca la carpeta en Supabase.
2. Obtiene el ID de Google Drive.
3. Consulta los archivos contenidos.
4. Devuelve una lista de materiales.

Ejemplo de respuesta:

```text
📄 Redes_TCPIP.pdf
📄 Cisco_Basics.docx
📄 Practica_VLAN.pptx
```

---

# 🔄 Flujo de Guardado de Archivos

```text
Telegram
   │
   ▼
Documento enviado
   │
   ▼
Get File (Telegram)
   │
   ▼
Get Configuración
   │
   ▼
Get Carpeta
   │
   ▼
Merge
   │
   ▼
Upload File (Google Drive)
   │
   ▼
Confirmación Telegram
```

---

# 🔄 Flujo de Consulta

```text
/ver IA
   │
   ▼
Get Configuración
   │
   ▼
Get Carpeta
   │
   ▼
Search Files and Folders
   │
   ▼
Enviar listado por Telegram
```

---

# 📁 Estructura de Carpetas Recomendada

```text
Google Drive
│
├── IA
├── Redes
├── Bases de Datos
├── Ingeniería de Software
├── Sistemas Operativos
└── Programación
```

---

# 🔮 Mejoras Futuras

## Descarga de Archivos

```bash
/obtener archivo.pdf
```

Permitir que el bot envíe nuevamente documentos almacenados.

---

## IA Integrada

Integración con Ollama para:

* Resumir PDFs.
* Responder preguntas sobre documentos.
* Crear apuntes automáticos.
* Generar cuestionarios de estudio.

---

## Búsqueda Inteligente

```bash
/buscar vlan
```

Buscar materiales por nombre o contenido.

---

# 👨‍💻 Autor

Pedro Fernando Botón

Proyecto desarrollado con n8n, Telegram, Google Drive y Supabase para la gestión automatizada de materiales académicos.
