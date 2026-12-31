# .drawio → PNG Converter

[![Ver en GitHub Pages](https://img.shields.io/badge/Demo-Live_Site-00e5a0?style=for-the-badge&logo=github)](https://svn11x.github.io/drawio_to_png/)

Una herramienta web minimalista y de alto rendimiento para convertir archivos de **diagrams.net** (`.drawio` o `.xml`) a imágenes **PNG** de alta resolución. También admite archivos **`.zip`** con carpetas y subcarpetas, conservando la estructura original en el ZIP de salida. 

A diferencia de otros convertidores, esta herramienta utiliza el **motor de renderizado oficial de draw.io** a través de su API de comunicación entre ventanas (`postMessage`), garantizando que el resultado sea 100% idéntico al que obtendrías en la aplicación de escritorio o web oficial.

## ✨ Características

* **Procesamiento por lotes:** Sube múltiples archivos simultáneamente.
* **Soporte ZIP con estructura:** Sube un `.zip` con carpetas o subcarpetas; los `.drawio/.xml` se convierten a `.png` y el ZIP final mantiene la misma estructura.
* **Fondo personalizable:** Elige entre fondo Blanco, Oscuro o Transparente antes de exportar.
* **Control de originales:** Por defecto se eliminan los `.drawio/.xml` del ZIP final y se reemplazan por PNG. Puedes desmarcar la opción para conservarlos junto al PNG.
* **Renderizado de alta calidad:** Exportación con escala $2x$ para mayor nitidez.
* **Salida en ZIP:** Empaqueta automáticamente todas tus imágenes convertidas en un solo archivo comprimido.
* **Logs en tiempo real:** Consola integrada para monitorear el estado de cada conversión.
* **Sin servidor (Serverless):** La lógica de la aplicación corre enteramente en el cliente (tu navegador).

## 🛠️ Tecnologías utilizadas

* **HTML5 / CSS3:** Interfaz moderna con tema oscuro y variables CSS.
* **Vanilla JavaScript:** Lógica ligera sin dependencias pesadas de framework.
* **JSZip:** Para la generación de archivos comprimidos en el lado del cliente.
* **Draw.io Embed API:** Uso de un `iframe` oculto conectado a `embed.diagrams.net` para el renderizado profesional.

## 🚀 Cómo usarlo

1.  **Carga:** Arrastra tus archivos `.drawio`, `.xml` o `.zip` al área designada o haz clic para buscarlos.
2.  **Configura:** Selecciona el color de fondo deseado en el selector.
3.  **Define los originales:** Mantén marcada la opción **"Eliminar archivos .drawio/.xml originales en el ZIP final"** si quieres que los diagramas originales sean reemplazados por PNG. Desmárcala si quieres conservarlos.
4.  **Convierte:** Haz clic en **"Convertir a PNG"**. Verás el progreso en la caja de salida (*output*).
5.  **Descarga:** Una vez finalizado, el botón **"Descargar ZIP"** se activará para que guardes el resultado.

## 🔒 Privacidad y Seguridad

La privacidad es una prioridad en este proyecto:
* **Sin base de datos:** No almacenamos tus archivos; todo ocurre en la memoria temporal de tu navegador.
* **Sin trackers:** No incluye Google Analytics, cookies ni píxeles de seguimiento.
* **Transparencia de datos:** Para poder renderizar el PNG, el XML de cada diagrama se envía de forma temporal al servidor oficial de JGraph Ltd (`embed.diagrams.net`). Los archivos ZIP se leen y reconstruyen en el navegador; su estructura, nombres de archivo y archivos no diagramas no se envían al servidor de renderizado.

## 🧠 Detalles Técnicos

El flujo de conversión sigue esta arquitectura:
1.  El navegador lee el archivo local mediante `FileReader`.
2.  Si el archivo es `.zip`, se descomprime en memoria con `JSZip` y se recorren sus entradas internas, incluyendo carpetas y subcarpetas.
3.  Los archivos `.drawio/.xml` se envían al motor oficial de draw.io mediante un `iframe` y `postMessage` con la acción `load`.
4.  Se solicita una acción `export` con formato `png`, escala `2x` y el fondo seleccionado.
5.  El `iframe` devuelve el `dataURL` de la imagen.
6.  El script reconstruye un ZIP de salida manteniendo las rutas originales: los archivos no diagramas se copian tal cual y los `.drawio/.xml` se reemplazan por `.png`, salvo que el usuario decida conservar los originales.

## 📄 Licencia

Este proyecto es de código abierto. Siéntete libre de clonarlo, modificarlo y adaptarlo a tus necesidades.

---

### Notas de instalación
No requiere instalación. Simplemente abre el archivo `index.html` en cualquier navegador moderno.

> [!TIP]
> Si trabajas con diagramas altamente confidenciales y tu política de empresa prohíbe conexiones externas, se recomienda utilizar la aplicación **draw.io Desktop**, que permite exportaciones 100% offline.
