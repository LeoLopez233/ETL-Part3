# 🗄️ ETL Parte 3 — Normalización Avanzada de Datos

**Arquitectura y Almacenamiento de Datos · Evaluación 2, Parte 3**
**Docente:** Hernán R. Sáez Talavera · **Sede:** Concepción-Talcahuano · **Fecha:** 03-06-2026

---

## 🌐 Aplicación en producción

La aplicación está desplegada públicamente en Render y disponible en todo momento:

🔗 **https://etl-part3-81si.onrender.com**

No requiere instalación. Solo abrir el navegador e ingresar a la URL.

---

## 📋 Descripción general

Aplicación web ETL (Extract, Transform, Load) desarrollada con **Python + Flask + SQLite** que normaliza tres tipos distintos de datasets a través de una interfaz web con pestañas. Cada módulo aplica transformaciones específicas, almacena los resultados en SQLite y genera un log de auditoría completo.

---

## 🏗️ Tecnologías utilizadas

| Componente | Tecnología |
|---|---|
| Backend | Python 3 + Flask |
| Base de datos | SQLite (3 archivos .db independientes) |
| Frontend | HTML + CSS + JavaScript vanilla |
| Mapa interactivo | Leaflet.js + OpenStreetMap |
| API de imágenes | Wikipedia API (sin key, gratis) |
| Datos de comunas | Dataset embebido INE Chile — Censo 2017 |
| Despliegue | Render.com (plan gratuito) |

---

## 📁 Estructura del proyecto

```
app/
├── app.py                  ← Servidor Flask + lógica ETL + SQLite
├── templates/
│   └── index.html          ← Interfaz web con 5 pestañas
├── uploads/
│   ├── famosos.db          ← Base de datos Ejercicio I y II
│   ├── lugares.db          ← Base de datos Ejercicio III
│   └── comunas.db          ← Base de datos Módulo Comunas
├── requirements.txt        ← Dependencias Python
├── Procfile                ← Configuración para Render
└── README.md               ← Este archivo
```

---

## 🧩 Módulos de la aplicación

### 🎭 Ejercicio I — Famosos y Fechas de Nacimiento

**Qué hace:** Normaliza un archivo con nombres de famosos y fechas de nacimiento en formatos inconsistentes.

**Transformaciones aplicadas:**
- Elimina la numeración al inicio de cada línea (`"1. Nombre"` → `"Nombre"`)
- Detecta y unifica 4 formatos de fecha distintos al formato chileno **DD-MM-YYYY**
- Calcula la **edad actual** de cada persona
- Activa un **flag de cumpleaños** si hoy es el día de nacimiento 🎂
- Elimina registros duplicados

**Tablas SQLite:**

| Tabla | Contenido |
|---|---|
| `FAMOSOS_RAW` | Datos originales sin modificar |
| `FAMOSOS_NORM` | Datos normalizados con fecha, edad y flag |
| `LOG_FAMOSOS` | Registro de cada transformación realizada |

**Formato del archivo de entrada:**
```
1. Nombre Completo - YYYY-MM-DD
2. Nombre Completo - DD/MM/YYYY
3. Nombre Completo - YYYY/MM/DD
4. Nombre Completo - DD-MM-YYYY
```

> Los registros con fechas históricas no parseables (ej: `"alrededor del 69 a.C."`) se marcan como **No disponible** y no se descartan — quedan en la tabla con edad vacía.

---

### 🖼️ Ejercicio II — Famosos con Imágenes (Wikipedia API)

**Qué hace:** Extiende el Ejercicio I mostrando la imagen de cada famoso obtenida desde Wikipedia.

**Funcionalidades:**
- Tarjetas con nombre, fecha y edad de cada famoso
- Botón **"Ver imagen"** que consulta la Wikipedia API en tiempo real
- Las imágenes se **almacenan en caché en SQLite** para no repetir consultas a la API
- Muestra la fuente de la imagen y la fecha exacta de captura
- Filtro de búsqueda en tiempo real por nombre

**API utilizada:** Wikipedia API (`en.wikipedia.org/w/api.php`) — sin clave de acceso, completamente gratuita.

---

### 📍 Ejercicio III — Lugares Históricos y Mapa

**Qué hace:** Normaliza un archivo de lugares históricos con dirección y georeferencia, los separa en 3 tablas relacionadas y los muestra en un mapa interactivo del mundo.

**Transformaciones aplicadas:**
- Parsea cada línea separada por `;` en sus 3 columnas
- Elimina duplicados por nombre + georeferencia
- Separa la dirección completa en: nombre\_calle, numero\_calle, ciudad\_estado\_provincia, país
- Extrae latitud y longitud de la georeferencia
- Muestra todos los lugares como marcadores en el mapa

**Tablas SQLite:**

| Tabla | Contenido |
|---|---|
| `LUGARES_RAW` | Datos originales del archivo |
| `Lugares` | Nombre único de cada lugar |
| `Georeferencias` | Latitud y longitud (relacionada con Lugares) |
| `Direcciones` | Dirección desglosada (relacionada con Lugares) |
| `LOG_LUGARES` | Registro de duplicados y eventos |

**Formato del archivo de entrada:**
```
Nombre del lugar;Dirección Completa;Georeferencia
Eiffel Tower;5 Avenue Anatole France, 75007 Paris, France;48.8584, 2.2945
Colosseum;Piazza del Colosseo 1, 00184 Roma, Italy;41.8902, 12.4922
```

> La primera línea debe ser el encabezado. Las columnas deben estar separadas por punto y coma (`;`). La georeferencia debe tener formato `latitud, longitud`.

**Mapa interactivo:**
- Muestra todos los lugares como marcadores sobre OpenStreetMap
- Al hacer clic en un marcador se muestra nombre, dirección y coordenadas
- Botón directo para **abrir el lugar en Google Maps**
- Filtro de búsqueda por nombre o país

---

### 🏘️ Módulo — Comunas de Chile

**Qué hace:** Normaliza nombres de comunas chilenas y los enriquece con datos oficiales de región y población.

**Dos formas de ingresar datos:**
1. **Escribir directamente** en el campo de texto (una comuna por línea)
2. **Cargar un archivo .TXT** con una lista de comunas

**Transformaciones aplicadas:**
- Limpia espacios al inicio, final y dobles internos
- Aplica el formato elegido por el usuario: Título, MAYÚSCULAS o minúsculas
- Elimina duplicados
- Busca cada comuna en el dataset oficial del INE y agrega región y habitantes

**Datos complementarios** (fuente: INE Chile — Censo 2017):
- Nombre oficial de la comuna
- Región a la que pertenece
- Cantidad de habitantes

**Log de auditoría incluye:**
- Fecha y hora de ejecución
- Cantidad de registros leídos
- Comunas consolidadas correctamente
- Duplicados eliminados
- Comunas no encontradas en el dataset oficial
- Errores producidos

**Tablas SQLite:**

| Tabla | Contenido |
|---|---|
| `COMUNAS_RAW` | Datos originales del archivo |
| `COMUNAS_NORM` | Datos normalizados con región y habitantes |
| `LOG_COMUNAS` | Resumen estadístico del proceso |

**Formato del archivo de entrada:**
```
Santiago
concepcion
TEMUCO
viña del mar
 Talcahuano
```

> Una comuna por línea. Se aceptan mayúsculas, minúsculas, con o sin tildes, con espacios extra. El sistema normaliza todo automáticamente antes de buscar.

---

## 📂 Archivos de prueba incluidos

El repositorio incluye los siguientes archivos para probar cada módulo:

| Archivo | Módulo | Descripción |
|---|---|---|
| `DATOS2026-2.txt` | Famosos | 97 registros con fechas en 4 formatos, duplicados y fechas históricas |
| `DATOS2026-3.TXT` | Lugares | 91 registros de lugares históricos mundiales con coordenadas |
| `DATOS_TEST.txt` | Comunas | 185 comunas chilenas con errores de formato, duplicados y espacios |

También se pueden usar **archivos propios** siempre que cumplan el formato descrito en cada módulo.

---

## ⚙️ Ejecución local

Si se desea ejecutar el proyecto de forma local:

```bash
# 1. Instalar dependencias
pip install flask gunicorn requests

# 2. Entrar a la carpeta
cd app

# 3. Ejecutar el servidor
python app.py

# 4. Abrir en el navegador
http://localhost:5000
```

---

## 🔄 Flujo ETL por módulo

```
ARCHIVO .TXT
     │
     ▼
 EXTRACT ──────► Tabla *_RAW (datos originales sin tocar)
     │
     ▼
TRANSFORM ─────► Limpiar · Normalizar · Eliminar duplicados
     │
     ▼
  LOAD ──────────► Tabla *_NORM (datos limpios y listos)
     │
     ▼
LOG / AUDITORÍA ► Tabla LOG_* (registro de cada cambio)
```

---

## 📤 Exportaciones disponibles

Cada módulo permite descargar los resultados procesados:

| Módulo | Archivos descargables |
|---|---|
| Famosos | `FAMOSOS_NORM.csv`, `FAMOSOS_log.txt` |
| Lugares | `DIRECCIONES_NORM.csv`, `LUGARES_log.txt` |
| Comunas | `COMUNAS_NORM.csv` |

---

## 📝 Notas importantes

- Los datos procesados **quedan guardados en la base de datos** entre sesiones. Al cargar un nuevo archivo, las tablas se vacían automáticamente y se reprocesa desde cero.
- Las imágenes de famosos obtenidas desde Wikipedia **se guardan en caché** en SQLite. Si un famoso ya tiene imagen guardada, no se vuelve a consultar la API.
- El plan gratuito de Render puede tardar unos segundos en responder si estuvo inactivo por más de 15 minutos.
