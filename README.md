# Traceroute-Website

> **Plataforma de visualización geográfica y análisis estadístico de datos de traceroute de red a nivel global**

---

## Descripción General

**TraceRoute** es una plataforma web para visualización geográfica y análisis estadístico de datos de traceroute de red. La aplicación procesa registros de traceroute sin procesar recopilados de diversas ubicaciones globales y los proyecta en un mapa interactivo, proporcionando información sobre el enrutamiento global de internet, latencia y transiciones de salto a salto.

El sistema está diseñado con una arquitectura "load-once, serve-many". Al iniciar, ingiere cientos de archivos CSV, los enriquece con metadatos de geolocalización de IP y pre-calcula un conjunto estadístico completo antes de exponer los datos a través de una API REST basada en Flask.

---

## Capacidades Principales

- **Visualización Global**: Interfaz interactiva basada en Mapbox que muestra rutas con curvas Bézier entre saltos de red
- **Análisis Estadístico**: Métricas agregadas por continente, país y servicio de destino (Amazon, Netflix, WhatsApp, etc.)
- **Dataset Extenso**: Cobertura en Africa (AF), Asia (AS), Europa (EU), América del Norte (NA), América del Sur (SA) y Oceanía (OC)
- **Exportación de Datos**: Capacidad para exportar datos de rutas procesadas e informes estadísticos

---

## Arquitectura del Sistema

La aplicación sigue una arquitectura de tres capas:

### 1. Capa de Ingesta de Datos

Recorre el directorio `Backend/Datos/` para localizar y analizar conjuntos de datos CSV con convención de nomenclatura: `{CONTINENTE}_{CIUDAD}_{SERVICIO}.csv` (ej: `AF_Cairo_Amz.csv`)

### 2. Capa de Procesamiento y Enriquecimiento

Convierte direcciones IP sin procesar en coordenadas geográficas y calcula métricas de latencia mediante geolocalización externa.

### 3. Capa de Presentación

Un servidor Flask que proporciona tanto la interfaz web como los endpoints de la API JSON.

### Flujo de Datos

```
Archivos CSV en Backend/Datos/
    ↓
TraceRutes.py (Ingesta de datos)
    ↓
ProcessRutes.py (Procesamiento y geolocalización)
    ↓
ProcessStats.py (Análisis estadístico)
    ↓
App.py (Servidor Flask)
    ↓
Frontend (Mapbox + Chart.js)
    ↓
Interfaz Web Interactiva
```

---

## Stack Tecnológico

| Componente | Tecnología | Rol |
|-----------|-----------|-----|
| **Backend** | Python 3.x, Flask | Servidor web y orquestación de API |
| **Procesamiento de Datos** | Pandas, NumPy | Manipulación de datos y cálculos estadísticos |
| **Geolocalización** | ip-api.com | Mapeo de direcciones IP a coordenadas Lat/Long |
| **Frontend UI** | Mapbox GL JS | Renderizado interactivo de mapas 3D/2D |
| **Visualización de Datos** | Chart.js | Gráficos estadísticos |
| **Almacenamiento** | Flat-file CSV / JSON | Almacenamiento de datos sin procesar y caché procesado |

---

## Estructura de Subsistemas Principales

### Backend Pipeline

El backend es responsable de transformar exportaciones CSV tipo WinMTR sin procesar en JSON estructurado. Gestiona el mapeo de nombres de archivo a metadatos como Continente, Ciudad y Servicio.

**Módulos principales:**
- `TraceRutes.py`: Ingesta y validación de datos CSV
- `ProcessRutes.py`: Procesamiento, enriquecimiento geográfico y cálculo de latencia
- `ProcessStats.py`: Análisis de métricas agregadas

### Motor Estadístico

Ubicado en `ProcessStats.py`, analiza rutas procesadas para identificar "saltos muertos" (timeouts marcados como `*`), calcular tiempos de respuesta promedio y clasificar servicios por rendimiento en diferentes regiones.

Calcula:
- Promedio de saltos por ruta
- Latencia mínima y máxima
- Tasa de saltos con timeout
- Ranking de servicios por performance
- Análisis por continente y país

### Frontend de Visualización

Una aplicación de una sola página (SPA) que utiliza:

- **Mapbox GL JS**: Para dibujar rutas geográficas con precisión
- **main.js & routes.js**: Lógica de interacción de mapas y carga de rutas
- **serverList.js**: Construcción dinámica del menú de navegación
- **statsLogic.js & stats.html**: Dashboard de estadísticas interactivo
- **Chart.js**: Representación gráfica de análisis

---

## Módulos de Código Principales

### App.py

Punto de entrada principal que:
- Inicializa el servidor Flask
- Orquesta la carga de datos al iniciar
- Expone endpoints REST para datos dinámicos
- Sirve archivos estáticos de la interfaz web

### TraceRutes.py

Responsable de:
- Localizar y enumerar archivos CSV en `Backend/Datos/`
- Parsear datos de traceroute en formato WinMTR
- Validar integridad de datos
- Mantener mapeos de metadatos (continente, ciudad, servicio)

### ProcessRutes.py

Realiza:
- Enriquecimiento con geolocalización IP
- Cálculo de latencias por salto
- Construcción de objetos de ruta estructurados
- Generación de caché JSON procesado

### ProcessStats.py

Analiza:
- Estadísticas globales de red
- Métricas por región geográfica
- Rendimiento de servicios
- Patrones de enrutamiento

---

## Referencia del Dataset de Traceroute

### Esquema CSV y Convención de Nombres

Los archivos CSV siguen el patrón: `{CONTINENTE}_{CIUDAD}_{SERVICIO}.csv`

**Ejemplo:**
- `AF_Cairo_Amz.csv`: Datos de Africa, Cairo, destino Amazon
- `AS_Tokyo_Netflix.csv`: Datos de Asia, Tokyo, destino Netflix
- `EU_London_WhatsApp.csv`: Datos de Europa, Londres, destino WhatsApp

### Estructura de Datos

Cada CSV contiene:
- Número de salto (hop number)
- IP del salto
- Nombre de host (si está resuelto)
- Latencia en milisegundos
- Estado del salto (* para timeout)

### Regiones Cubiertas

- **Africa (AF)**: Cairo, Lagos, Johannesburgo, etc.
- **Asia (AS)**: Tokyo, Delhi, Singapore, Bangkok, etc.
- **Europa (EU)**: Londres, Berlin, Paris, Amsterdam, etc.
- **América del Norte (NA)**: Nueva York, Los Ángeles, Toronto, etc.
- **América del Sur (SA)**: Sao Paulo, Buenos Aires, Lima, etc.
- **Oceanía (OC)**: Sydney, Auckland, Melbourne, etc.

---

## API REST de Flask

### Rutas de Vista Estática

- `/`: Página principal con mapa interactivo
- `/stats`: Dashboard de estadísticas
- `/about`: Información sobre el proyecto

### Endpoints de API Dinámica

Retornan datos en formato JSON:

- `GET /api/routes`: Lista todas las rutas disponibles
- `GET /api/routes/<route_id>`: Obtiene datos detallados de una ruta específica
- `GET /api/stats/global`: Estadísticas globales
- `GET /api/stats/continent/<continent>`: Estadísticas por continente
- `GET /api/stats/country/<country>`: Estadísticas por país
- `GET /api/services`: Lista de servicios con datos agregados

---

## Interfaz Frontend

### Visualizador de Mapa Interactivo

Componentes principales:
- Mapa base con tiles de Mapbox
- Capas de rutas con curvas Bézier
- Markers de saltos de red
- Popups de información interactiva
- Controles de zoom y pan

### Lista de Servidores y Navegación

- Menú dinámico construido desde datos disponibles
- Filtrado por continente, ciudad y servicio
- Selección rápida de rutas
- Estadísticas resumidas por servidor

### Dashboard de Estadísticas

Displays gráficos incluyendo:
- Gráficos de barras por continente
- Gráficos de líneas de latencia
- Tablas de ranking de servicios
- Heatmaps de cobertura global

---

## Glosario de Términos

- **Traceroute**: Comando de red que muestra la ruta IP de un paquete hacia su destino
- **Salto (Hop)**: Cada punto intermedio en la ruta de red
- **Latencia**: Tiempo de respuesta en milisegundos desde el origen
- **Geolocalización**: Mapeo de dirección IP a ubicación geográfica (Lat/Long)
- **WinMTR**: Herramienta Windows para diagnóstico de traceroute (formato de datos base)
- **Timeout**: Salto que no responde, marcado como `*`
- **Bézier Curve**: Curva suave que conecta dos puntos en el mapa
- **SPA**: Single Page Application; aplicación web que carga todo en una página

---

## Instalación y Ejecución

### Requisitos

- Python 3.7 o superior
- Bibliotecas: Flask, Pandas, NumPy, requests
- Navegador web moderno con soporte para Mapbox GL JS

### Pasos

1. Clonar el repositorio
2. Instalar dependencias: `pip install -r requirements.txt`
3. Ejecutar: `python App.py`
4. Acceder a `http://localhost:5000` en el navegador

---

## Licencia y Propiedad Intelectual

Para consultas sobre licencia, contacta al desarrollador original a través del repositorio de GitHub.

---

## Autoría

Este proyecto fue desarrollado por **Juan Diego Murillo Nope**.
