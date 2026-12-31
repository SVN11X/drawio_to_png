[Lee esta página en español](README.md)

# .drawio to PNG converter

A web page that turns your diagrams into images, several at once.

**[Open the page](https://svn11x.github.io/drawio_to_png/)**

![The page with the area to drop files, the background color and the option about the originals.](docs/images/capture-page.en.svg)

## The idea in one minute

You have a folder of diagrams made in draw.io and you need to paste them in a report. Opening and exporting each one by hand takes a long time.

With this page you do it in one go:

1. **📂 Load.** Drop your files, or a ZIP with folders.
2. **🎨 Choose.** Select a white, dark or transparent background.
3. **▶️ Convert.** Press **Convertir a PNG** and watch the progress on screen.
4. **⬇️ Download.** You get a ZIP that keeps your folders.

## Words you will find

| Word | What it means |
| --- | --- |
| draw.io | A free program to draw diagrams, also called diagrams.net. |
| .drawio | The file where that program keeps a diagram. |
| PNG | An image that almost any program opens. |
| ZIP | A file that packs several files into one. |

## Quick start

To use it, just [open the page](https://svn11x.github.io/drawio_to_png/) with an internet connection. You install nothing. The page is in Spanish.

If you prefer your own copy, you need [Git](https://git-scm.com/downloads), the program that downloads the project. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/drawio_to_png
cd drawio_to_png
```

Then open the file `index.html` in your browser. It also needs internet. To try it, use a diagram from the [examples_web](examples_web) folder.

By default, the final ZIP has the PNG files in place of the original diagrams. Your own files are not touched. If you want both in the ZIP, clear the option before you convert.

## One step further: what happens inside

![You pick the files, the embed.diagrams.net service draws each diagram and you download a ZIP.](docs/images/how-it-works.en.svg)

Your browser reads the files and opens the ZIP. Then it sends the content of each diagram to `embed.diagrams.net`, the official draw.io service, which draws it and returns the image. The final ZIP is built in your browser.

For this reason **do not use it with confidential diagrams**. For those, use the draw.io desktop program, which exports without a connection.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See every feature, the privacy notes and the technical details | [Reference](docs/reference.md) |
| See how the examples folder is organized | [Guide to the examples](examples_web/00_LEEME_ESTRUCTURA.md) |
| Read the code | [index.html](index.html) |

## Contributing

You can open an issue, which is a report or a question on GitHub, or propose a change.

## License

No license was chosen yet. Until then, the rights stay with the author.
