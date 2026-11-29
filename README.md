# Finanzas I | Unidad II

## Estructura de financiamiento, costo de fondeo y rentabilidad de la banca peruana (2017-2025)

**Universidad Nacional del Centro del Perú**  
**Facultad de Economía** | Finanzas I (055D) | Tema N.º 60 | Semestre 2026-II

| Información académica | Detalle |
|---|---|
| Estudiante | Mirian Angela Romero Ramón |
| Código de matrícula | `2024200523C` |
| Docente | Dr. Ciro Iván Machacuay Meza |
| Período de estudio | Enero de 2017 - diciembre de 2025 |
| Instituciones de origen de los datos | Superintendencia de Banca, Seguros y AFP (SBS) y Banco Central de Reserva del Perú (BCRP) |

## Presentación

Este repositorio reúne los **productos académicos**, los **archivos de desarrollo** y la **base de datos con sus códigos de procesamiento y análisis** elaborados para la Unidad II del curso Finanzas I.

La investigación estudia la relación entre la estructura de financiamiento, el costo de fondeo y la rentabilidad de las entidades bancarias peruanas durante 2017-2025. A partir de información pública de la SBS y del BCRP, se construye una base de datos de tipo panel y se realizan análisis descriptivos y econométricos. Los resultados se interpretan como **asociaciones estadísticas**, no como efectos causales.

## Accesos rápidos

| Recurso | Acceso |
|---|---|
| **Dashboard interactivo** | [Abrir visualización en línea](https://romeroramonmirianangela.github.io/DASHBOARD/) |
| **Código del Dashboard** | [Ver repositorio del Dashboard](https://github.com/RomeroRamonMirianAngela/DASHBOARD) |
| **Repositorio técnico de datos y códigos** | [Consultar repositorio independiente](https://github.com/RomeroRamonMirianAngela/BASE-DE-DATOS-Y-CODIGOS_ROMERO-RAMON-MIRIAN-ANGELA_U2) |

> **Nota:** Este es el repositorio de **entrega integral de la Unidad II**. El repositorio técnico enlazado arriba es independiente y contiene la documentación especializada del procesamiento y análisis de datos.

## Organización de la entrega

El contenido se distribuye en tres carpetas principales:

### N.º 1 - Producto

[**Abrir carpeta Producto**](./N%C2%B01%20PRODUCTO%20ROMERO%20RAMON%20MIRIAN%20ANGELA_U2/)

Incluye los materiales académicos para consulta y evaluación:

- Artículo de investigación en PDF.
- Presentación Beamer en PDF.
- Póster académico en PDF.
- Colección de 20 pósteres de artículos revisados.
- Traducciones y documentos de revisión de artículos.
- Documento de acceso al Dashboard en PDF, cuando se incorpore a la entrega.

### N.º 2 - Desarrollo

[**Abrir carpeta Desarrollo**](./N%C2%B02%20DESARROLLO%20ROMERO%20RAM%C3%93N%20MIRIAN_U2/)

Contiene los proyectos y archivos editables utilizados para elaborar los productos, principalmente archivos ZIP con fuentes y plantillas de **Typst** para el artículo, la presentación y los pósteres. El proyecto Typst del documento de acceso al Dashboard se archiva aquí cuando se adjunta.

### N.º 3 - Base de datos y códigos

[**Abrir carpeta Base de datos y códigos**](./N%C2%B03%20BASE%20DE%20DATOS%20Y%20C%C3%93DIGOS_ROMERO%20RAMON%20MIRIAN%20ANGELA_U2/)

Reúne los insumos, procedimientos y resultados del análisis cuantitativo:

| Elemento | Contenido |
|---|---|
| `codigo/` | Scripts de extracción por API, scraping, limpieza y análisis. |
| `datos_crudos/` | Archivos obtenidos de las fuentes oficiales. |
| `datos_procesados/` | Bases consolidadas, paneles de análisis, controles y diagnósticos. |
| `salidas/` | Tablas de resultados y figuras. |
| `diccionario_variables.md` | Definición, fuente, unidad y construcción de las variables. |
| `incidencias_fuente.md` | Registro de incidencias y limitaciones de las fuentes. |
| `requirements.txt` | Dependencias de Python. |
| `log_ejecucion.txt` | Registro de las ejecuciones documentadas. |
| `README.md` | Guía **técnica**, específica para reproducir la base y el análisis. |

Para instalar dependencias, ejecutar los scripts, verificar la base procesada y consultar las especificaciones econométricas, utiliza el **[README técnico de la carpeta N.º 3](./N%C2%B03%20BASE%20DE%20DATOS%20Y%20C%C3%93DIGOS_ROMERO%20RAMON%20MIRIAN%20ANGELA_U2/README.md)**. No debe confundirse con este README general.

## Dashboard interactivo

El Dashboard es un recurso complementario para explorar visualmente los resultados de la investigación, mientras que el repositorio de GitHub asociado permite consultar su proyecto de publicación.

- **Visualización:** https://romeroramonmirianangela.github.io/DASHBOARD/
- **Repositorio del Dashboard:** https://github.com/RomeroRamonMirianAngela/DASHBOARD

El Dashboard no reemplaza el artículo ni las tablas de resultados; funciona como una herramienta adicional para su consulta.

## Fuentes y alcance del análisis

Los datos proceden de fuentes oficiales:

- **SBS:** reportes estadísticos del sistema bancario, obtenidos mediante descarga programática.
- **BCRP:** series de tasas pasivas TIPMN y TIPMEX, obtenidas mediante API.

La documentación detallada de variables, archivos de origen, procedimientos de limpieza, muestras y pruebas econométricas se encuentra en la carpeta N.º 3. El costo de fondeo utilizado es un **indicador contable construido para esta investigación**; no debe confundirse con el costo promedio ponderado de capital (WACC).

## Orientación para la revisión

Se recomienda comenzar con el **artículo y la presentación** en la carpeta N.º 1, consultar el **Dashboard** para la visualización complementaria, revisar los **fuentes editables** en la carpeta N.º 2 y, finalmente, acudir a la carpeta N.º 3 para inspeccionar las bases, los scripts y la trazabilidad de los resultados.

---

**Autora:** Mirian Angela Romero Ramón  
**Universidad Nacional del Centro del Perú - Facultad de Economía**  
**Finanzas I - Unidad II (2026-II)**
