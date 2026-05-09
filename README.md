# rasterInfoR

`rasterInfoR` es una aplicación **Shiny** para explorar series temporales raster desde R. Permite cargar una pila de archivos raster, visualizar una capa por timestep, consultar valores por clic, revisar propiedades espaciales y comparar curvas temporales con filtros de suavizado.

> Estado del proyecto: demo inicial (`v0.1`). El repositorio contiene una aplicación Shiny monolítica en `app.R` y requiere ajustes antes de usarse en producción.

## Funcionalidades principales

- **Visualización de raster por capa:** muestra una capa de la pila raster y permite cambiar el timestep con un slider.
- **Consulta interactiva de valores:** al hacer clic sobre el raster, extrae el valor de todas las capas para esa coordenada.
- **Serie temporal del punto seleccionado:** grafica los valores extraídos por capa como una serie temporal.
- **Filtros de suavizado opcionales:** permite superponer curvas Savitzky-Golay y Whittaker sobre la serie temporal.
- **Mapa base contextual:** centra un mapa Leaflet con imagen satelital de Esri en el centro del raster.
- **Resumen de propiedades raster:** informa número de capas, resolución, dimensiones y proyección.

## Requisitos

### Software

- R 4.x o superior recomendado.
- RStudio es opcional, pero útil para ejecutar aplicaciones Shiny.

### Paquetes de R

Instala las dependencias con:

```r
install.packages(c(
  "raster",
  "pracma",
  "ptw",
  "shiny",
  "shinydashboard",
  "leaflet",
  "sp"
))
```

> Nota: `sp` se usa de forma implícita para `SpatialPoints` y transformaciones de coordenadas.

## Uso rápido

1. Clona el repositorio:

   ```bash
   git clone https://github.com/djwillichile/rasterInfoR.git
   cd rasterInfoR
   ```

2. Abre `app.R` y reemplaza la ruta placeholder:

   ```r
   ras <- stack(list.files("/path/to/your/rasters", full.names = TRUE))
   ```

   por el directorio local que contiene tus archivos raster, por ejemplo:

   ```r
   ras <- stack(list.files("data/rasters", full.names = TRUE))
   ```

3. Asegúrate de que los archivos raster del directorio correspondan a la misma grilla espacial y que puedan apilarse con `raster::stack()`.

4. Ejecuta la aplicación:

   ```r
   shiny::runApp()
   ```

5. En la interfaz:
   - selecciona una capa con **Plot Timestep**;
   - haz clic sobre el raster para obtener valores por capa;
   - activa/desactiva filtros desde el panel lateral;
   - revisa el mapa base y las propiedades del raster.

## Estructura del repositorio

```text
.
├── app.R       # Aplicación Shiny principal
├── LICENSE     # Licencia GPL-3.0
└── README.md   # Documentación general del proyecto
```

## Evaluación técnica del estado actual

### Fortalezas

- La propuesta resuelve un flujo útil para teledetección y análisis SIG: inspeccionar valores temporales raster desde una interfaz interactiva.
- El alcance está bien definido para una demo: mapa, propiedades, valores y serie temporal en una sola pantalla.
- Usa librerías ampliamente conocidas en el ecosistema R geoespacial y Shiny.
- La licencia GPL-3.0 permite reutilización, distribución y modificación bajo términos claros.

### Riesgos y brechas detectadas

- **Ruta de datos hardcodeada:** la aplicación depende de `"/path/to/your/rasters"`; conviene mover esta configuración a un selector de archivos, variable de entorno o archivo de configuración.
- **Objeto `ras` usado fuera de su alcance:** `ras` se crea dentro de `server`, pero se usa en la definición de `ui` para calcular `nlayers(ras)`. Esto puede impedir iniciar la app si `ras` no existe en el entorno global.
- **Dependencia implícita de `sp`:** el código usa `SpatialPoints`, `crs` y `spTransform`; se recomienda declarar `library(sp)` o migrar a `sf`/`terra`.
- **Paquete `raster` en mantenimiento:** para nuevos desarrollos geoespaciales en R se recomienda evaluar una migración progresiva a `terra`.
- **Sin datos de ejemplo:** falta un raster pequeño reproducible para validar la instalación y mostrar el flujo completo.
- **Sin pruebas automatizadas:** no hay checks de carga, validación de raster, ni pruebas para funciones de extracción/suavizado.
- **Sin manejo de errores:** si no hay archivos, las capas no tienen el mismo extent/resolución, o el usuario hace clic fuera del raster, la app podría fallar.
- **Documentación original mínima:** antes de esta actualización no existían instrucciones completas de instalación, uso, limitaciones ni roadmap.

## Recomendaciones prioritarias

1. **Parametrizar la entrada de datos:** agregar un selector de directorio/archivo o una variable `RASTER_DIR` para evitar editar código fuente.
2. **Resolver el alcance de `ras`:** cargar la pila antes de construir el `ui`, o generar controles dinámicos desde el servidor con `renderUI()`/`updateSliderInput()`.
3. **Agregar validaciones:** comprobar que existan archivos, que `stack()` pueda crearse y que `nlayers(ras) > 0` antes de renderizar.
4. **Incluir datos de ejemplo livianos:** agregar o documentar un dataset público pequeño para pruebas.
5. **Separar lógica de interfaz:** mover funciones de carga, extracción y filtrado a archivos `R/` para facilitar pruebas.
6. **Crear pruebas mínimas:** usar `testthat` para validar carga de rasters, extracción por coordenadas y manejo de errores.
7. **Preparar despliegue:** documentar cómo ejecutar localmente, en Shiny Server o en Posit Connect.

## Roadmap sugerido

- [ ] Selector de archivos raster desde la interfaz.
- [ ] Parámetros configurables para filtros Savitzky-Golay y Whittaker.
- [ ] Exportación CSV de la serie temporal seleccionada.
- [ ] Soporte para `terra::SpatRaster`.
- [ ] Mapa con overlay raster y punto seleccionado.
- [ ] Datos de ejemplo y pruebas automatizadas.
- [ ] Guía de despliegue.


## Despliegue en GitHub Pages

Este repositorio queda preparado para publicar una página estática de presentación desde `docs/` usando GitHub Actions. La URL esperada del sitio de proyecto es:

```text
https://djwillichile.github.io/rasterInfoR/
```

### Alcance de este despliegue

GitHub Pages sirve archivos estáticos, por lo que no ejecuta el proceso R necesario para una aplicación Shiny tradicional. En este repositorio, GitHub Pages se usa como una **landing page** con documentación, enlace al repositorio e instrucciones de ejecución.

Para publicar la aplicación interactiva completa hay tres caminos recomendados:

1. **shinyapps.io o Posit Connect:** opción más directa para ejecutar `app.R` como app Shiny con backend R.
2. **Shiny Server:** opción adecuada si se cuenta con un servidor propio.
3. **Shinylive:** opción experimental para ejecutar Shiny en el navegador y alojarlo en GitHub Pages; requiere validar compatibilidad de paquetes como `raster`, `sp`, `leaflet`, `ptw` y el acceso a datos raster.

### Activación en GitHub

1. Sube este repositorio a GitHub en la cuenta `djwillichile`.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **GitHub Actions**.
4. Haz push a `main`, `master` o `work`. El workflow `.github/workflows/pages.yml` publicará el contenido de `docs/`.
5. Abre `https://djwillichile.github.io/rasterInfoR/` cuando termine la acción.

## Licencia

Este proyecto está publicado bajo la licencia **GNU General Public License v3.0**. Revisa `LICENSE` para más detalles.
