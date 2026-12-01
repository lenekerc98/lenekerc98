<div align="center">

# Neil Cedeño Zambrano
### **Ingeniero de Software | Full-Stack Developer**

📍 Guayaquil, Ecuador &nbsp;|&nbsp; 🎓 Ingeniería de Software — Universidad de Guayaquil

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-lenekerc98-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lenekerc98/)
[![Email](https://img.shields.io/badge/Email-leneker.cedenoz%40hotmail.com-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white)](mailto:leneker.cedenoz@hotmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-lenekerc98-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lenekerc98)

</div>

---

## 🧠 Enfoque de Ingeniería

Diseño y construyo software web **de punta a punta** —desde el modelado de datos y arquitectura backend hasta interfaces interactivas de alto rendimiento y despliegue en la nube— con énfasis en **código limpio, confiabilidad operativa y resolución de problemas complejos**.

| Área Técnica | Especialidad |
| :--- | :--- |
| 🗺️ **Sistemas Geoespaciales (GIS)** | Edición topológica en navegador (Leaflet / Turf.js / Proj4), motores PostGIS / GeoAlchemy2, parsers de planos CAD (`.dxf`) y Shapefiles, ortofotos en AWS S3 y operación **Offline-First** (PWA + IndexedDB). |
| ⚡ **Arquitectura Full-Stack & Tiempo Real** | Aplicaciones SPA/PWA con React 19 + TypeScript, APIs ASGI con FastAPI / Node.js, sincronización en tiempo real (WebSockets), bases de datos PostgreSQL / SQL Server y auditoría transaccional RBAC. |
| 🤖 **IA Aplicada, Bioacústica & OCR** | Pipelines de procesamiento digital de audio (`Librosa`), inferencia con Redes Neuronales Convolucionales (`TensorFlow / Keras`) y visión/OCR en WebAssembly (`Tesseract.js`). |
| 🔐 **Criptografía Documental & QA** | Firma electrónica PKCS#12 (`.p12` con `node-forge` + `pdf-lib`, `pyHanko`), verificación QR, pruebas unitarias (`Vitest`), pruebas E2E (`Playwright`) y contenedores `Docker`. |

---

## 📂 Bitácora Técnica de Proyectos

### 1. 🗺️ Sistema Geoportal Catastral & Motor GIS
> Plataforma GIS Full-Stack para gestión catastral, edición topológica de linderos estilo QGIS en navegador, visualización de ortofotos de alta resolución y trabajo de campo sin conexión.

* **Arquitectura & Retos Técnicos Resueltos:**
  * **Motor GIS en Cliente:** Renderizado optimizado en Canvas para miles de predios con herramientas interactivas de dibujo, fraccionamiento/desmembración geométrica (`SplitPolygonTool`), edición de vértices/linderos (`QgisLinderosEditor`) y mediciones geodésicas (`Turf.js` + `Proj4`).
  * **Procesamiento CAD & Shapefiles:** Backend geoespacial con **PostGIS, GeoAlchemy2 y Shapely** que ingesta y convierte planos de AutoCAD (`.dxf` con `ezdxf`) y Shapefiles (`.shp/.zip`), con normalización de sistemas de coordenadas y validación topológica.
  * **Ortofotos Cloud & Modo Offline:** Streaming y catalogación de mosaicos raster desde **AWS S3 (`boto3`)**, interoperabilidad híbrida con **SQL Server** y almacenamiento local persistente con **IndexedDB + PWA** para operación sin internet.
* **Stack:** `React 19` · `Vite` · `Leaflet` · `Turf.js` · `Proj4` · `IndexedDB/PWA` · `Python` · `FastAPI` · `PostgreSQL/PostGIS` · `GeoAlchemy2` · `Shapely` · `ezdxf` · `SQL Server` · `AWS S3` · `Docker`
* **Repositorios:** [![Frontend GIS](https://img.shields.io/badge/Repo-geoportal--frontend-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/geoportal-frontend) &nbsp; [![Backend PostGIS](https://img.shields.io/badge/Repo-geoportal--backend-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/geoportal-backend)

---

### 2. 🏛️ Sistema de Gestión de Asambleas de Accionistas & Votación en Tiempo Real
> Plataforma corporativa Full-Stack de misión crítica para automatizar juntas generales de accionistas, cálculo dinámico de quórum, votación electrónica ponderada y proyección en sala.

* **Arquitectura & Retos Técnicos Resueltos:**
  * **Quórum y Escrutinio Ponderado:** Registro de titulares, apoderados y vínculos con cálculo automático del porcentaje de capital social presente y portal móvil de votación (`Votacion_App_Page`) ponderado por acciones.
  * **Cabina de Control ↔ Proyector en Sala:** Sincronización en tiempo real entre el panel operador (`ProyeccionControl_Page`) y la pantalla de auditorio (`Proyector_Page`) con métricas en vivo (`Recharts`).
  * **Documentos Firmados & Comunicaciones:** Generación automatizada de actas/reportes PDF y Excel (`ReportLab`, `xhtml2pdf`, `openpyxl`) con soporte criptográfico (`pyHanko`), envíos masivos con plantillas HTML y auditoría RBAC.
* **Stack:** `React 19` · `TypeScript` · `Vite` · `Bootstrap 5` · `Recharts` · `FastAPI` · `Python` · `SQLAlchemy 2` · `PostgreSQL` · `WebSockets` · `pyHanko` · `ReportLab`
* **Repositorio:** [![Full-Stack](https://img.shields.io/badge/Repo-proyecto--sistema--asamblea-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/proyecto-sistema-asamblea)

---

### 3. 🦜 BirdIA — Plataforma Bioacústica con Deep Learning (Bosque Protector Cerro Blanco)
> Aplicación Web Progresiva (PWA) y API de inferencia con Redes Neuronales Convolucionales (CNN) para identificar especies de aves a partir de grabaciones acústicas en campo y georreferenciar avistamientos.

* **Arquitectura & Retos Técnicos Resueltos:**
  * **Pipeline DSP + Deep Learning:** Limpieza de señal, normalización de muestreo y extracción de espectrogramas Mel/MFCC con **Librosa / SciPy**, conectados a una **CNN entrenada en TensorFlow / Keras 3** que retorna el *Top-K* de especies con porcentajes de confianza.
  * **Captura en Campo & Cartografía:** Grabación directa desde micrófono en navegador (`PWA` con soporte HTTPS/GPS) y visualización geoespacial de detecciones sobre mapas interactivos **Leaflet**.
  * **Telemetría & Despliegue Cloud:** Historial persistido en **PostgreSQL**, paneles analíticos por rol (Investigador / Admin), autenticación JWT y empaquetado listo para contenedores **Docker / Render**.
* **Stack:** `Python` · `FastAPI` · `TensorFlow` · `Keras 3` · `Librosa` · `SciPy` · `PostgreSQL` · `React 19` · `TypeScript` · `Leaflet` · `PWA` · `Docker`
* **Repositorios:** [![Frontend PWA](https://img.shields.io/badge/Repo-Tesis__proyecto__Frontend-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/Tesis_proyecto_Frontend) &nbsp; [![Backend CNN](https://img.shields.io/badge/Repo-Tesis__proyecto__Backend-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/Tesis_proyecto_Backend)

---

### 4. 🏥 Salud123 — Plataforma de Salud Ocupacional, OCR Clínico & Firma Digital `.p12`
> Sistema clínico ocupacional estructurado por dominios (DDD / Clean Frontend) para gestión B2B de empresas, fichas médicas ocupacionales (FEMO), digitalización OCR de laboratorios y certificados firmados criptográficamente.

* **Arquitectura & Retos Técnicos Resueltos:**
  * **Firma Electrónica PKCS#12 en Navegador:** Lectura de certificados `.p12` con `node-forge`, generación de PDFs con `pdf-lib`, estampado de sello médico e incrustación de **código QR** enlazado a un portal público de verificación de autenticidad.
  * **Escáner OCR & Motor de Reglas Clínicas:** Extracción automática de biomarcadores desde imágenes de laboratorio usando **Tesseract.js (WebAssembly)** con evaluación automática de valores fuera de rango (`examEvaluator.ts`).
  * **Gestión Corporativa B2B:** Importación masiva de nóminas desde Excel (`read-excel-file`), impresión estandarizada FEMO A4, portal del colaborador y módulo de auditoría y cumplimiento.
* **Stack:** `React 19` · `TypeScript` · `Vite` · `Tailwind CSS 4` · `Tesseract.js` · `node-forge` · `pdf-lib` · `QRCode` · `read-excel-file`
* **Repositorio:** [![Salud123](https://img.shields.io/badge/Repo-prototipo__salud-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/prototipo_salud)

---

### 5. 🏨 Plataforma de Booking & Gestión de Operaciones Hoteleras (Manta)
> Aplicación web modular (*Feature-Sliced + Repository Pattern*) para exploración geográfica de hoteles, reservas con control de disponibilidad, recepción operativa y pipeline completo de pruebas automatizadas.

* **Arquitectura & Retos Técnicos Resueltos:**
  * **Dominio Desacoplado:** Separación clara entre reglas de negocio (disponibilidad, *deadlines*, políticas de llegada, enlaces de pago), capa de repositorios y módulos de mensajería bidireccional huésped ↔ recepción.
  * **Cartografía Interactiva:** Mapa con **Leaflet** de hoteles en Manta, tarifas, catálogo de habitaciones y vistas operativas de recepción.
  * **Ingeniería de Calidad (QA Pipeline):** Pruebas unitarias con **Vitest**, pruebas **End-to-End en Chromium con Playwright**, análisis estático ultrarrápido con **Oxlint / Oxfmt** y despliegue CI/CD mediante **GitHub Actions**.
* **Stack:** `React 19` · `TypeScript` · `Vite 8` · `Tailwind CSS 4` · `Leaflet` · `Playwright` · `Vitest` · `Oxlint` · `GitHub Actions`
* **Repositorio:** [![Booking Hotelero](https://img.shields.io/badge/Repo-Prototipo__BookingHotelero-181717?style=flat-square&logo=github)](https://github.com/lenekerc98/Prototipo_BookingHotelero)

---

## 🛠️ Stack Tecnológico

### Frontend, GIS & UI/UX
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet_/_Turf.js-199900?style=flat-square&logo=leaflet&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![PWA](https://img.shields.io/badge/PWA_/_IndexedDB-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

### Backend, Bases de Datos & IA
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_/_GeoAlchemy2-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow_/_Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Librosa](https://img.shields.io/badge/Librosa_DSP-FFB000?style=flat-square)
![Tesseract](https://img.shields.io/badge/Tesseract.js_OCR-4285F4?style=flat-square)

### Cloud, DevOps, Testing & Seguridad
![AWS](https://img.shields.io/badge/AWS_(S3_/_RDS_/_EC2)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright_E2E-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_&_PKCS%2312-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Git](https://img.shields.io/badge/Git_&_GitHub-F05032?style=flat-square&logo=git&logoColor=white)

---

## 📊 Actividad en GitHub

<div align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=lenekerc98&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&locale=es" alt="Estadísticas de GitHub de lenekerc98" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lenekerc98&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&locale=es" alt="Lenguajes más usados por lenekerc98" />
</div>

---

<div align="center">
  <i>"Construyendo software robusto, escalable y orientado a resolver problemas reales."</i>
</div>
