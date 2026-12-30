[Read this page in English](README.en.md)

# Convertidor de .drawio a PNG

Una página web que convierte tus diagramas en imágenes, varios a la vez.

**[Abrir la página](https://svn11x.github.io/drawio_to_png/)**

![La página con el área para arrastrar archivos, el color de fondo y la opción sobre los originales.](docs/images/capture-page.es.svg)

## La idea en un minuto

Tienes una carpeta con diagramas hechos en draw.io y necesitas pegarlos en un informe. Abrir cada uno y exportarlo a mano toma mucho tiempo.

Con esta página lo haces de una sola vez:

1. **📂 Carga.** Arrastra tus archivos, o un ZIP con carpetas.
2. **🎨 Elige.** Selecciona fondo blanco, oscuro o transparente.
3. **▶️ Convierte.** Pulsa **Convertir a PNG** y mira el avance en pantalla.
4. **⬇️ Descarga.** Recibes un ZIP que conserva tus carpetas.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| draw.io | Un programa gratuito para dibujar diagramas, también llamado diagrams.net. |
| .drawio | El archivo donde ese programa guarda un diagrama. |
| PNG | Una imagen que abre casi cualquier programa. |
| ZIP | Un archivo que junta varios archivos en uno solo. |

## Inicio rápido

Para usarla basta con [abrir la página](https://svn11x.github.io/drawio_to_png/) con conexión a internet. No instalas nada.

Si prefieres tener tu propia copia, necesitas [Git](https://git-scm.com/downloads), el programa que descarga el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/drawio_to_png
cd drawio_to_png
```

Después abre el archivo `index.html` en tu navegador. También necesita internet. Para probar, usa un diagrama de la carpeta [examples_web](examples_web).

Por defecto, el ZIP final trae los PNG en lugar de los diagramas originales. Tus archivos no se tocan. Si quieres los dos en el ZIP, desmarca la opción antes de convertir.

## Un paso más: qué pasa por dentro

![Eliges los archivos, el servicio embed.diagrams.net dibuja cada diagrama y tú descargas un ZIP.](docs/images/how-it-works.es.svg)

Tu navegador lee los archivos y abre el ZIP. Luego envía el contenido de cada diagrama a `embed.diagrams.net`, el servicio oficial de draw.io, que lo dibuja y devuelve la imagen. El ZIP final se arma en tu navegador.

Por eso **no la uses con diagramas confidenciales**. Para ellos, usa el programa draw.io de escritorio, que exporta sin conexión.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver todas las funciones, la privacidad y los detalles técnicos | [Referencia](docs/reference.md) |
| Ver cómo está ordenada la carpeta de ejemplos | [Guía de ejemplos](examples_web/00_LEEME_ESTRUCTURA.md) |
| Leer el código | [index.html](index.html) |

## Contribuir

Puedes abrir un issue, que es un aviso o una pregunta en GitHub, o proponer un cambio.

## Licencia

Todavía no se ha elegido una licencia. Mientras tanto, los derechos son del autor.
