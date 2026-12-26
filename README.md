# IDMLBridge

## LaTeX ↔ Adobe InDesign through IDML

**Version: 0.2.21.0 · Windows · Free to download and use**

[Русский](README.ru.md) · [User guide](docs/guide.en.md) · [Website](https://mtscript.ru/documents/item/en/idmlbridge) · [YouTube](https://www.youtube.com/@mt-script)

IDMLBridge helps scientific editors and typesetters move a **LaTeX manuscript into Adobe InDesign** and create an **editable LaTeX project from an existing InDesign layout**. It uses IDML, the interchange format that InDesign can export and open. Equation graphics containing MathType data can be converted back to LaTeX.

**[Download the application from mtscript.ru](https://mtscript.ru/documents/item/en/idmlbridge#idmlbridge-download)**

This repository contains documentation and screenshots. GitHub’s **Code → Download ZIP** downloads these materials; use the link above to obtain the Windows application. Application source code is not published here.

![IDMLBridge main window](docs/images/idmlbridge-en.png)

## Main workflows

| Workflow | Input | Output |
| --- | --- | --- |
| LaTeX → IDML | Main `.tex` file, project assets and an `.idml` template | An IDML publication with associated equation and image folders. |
| IDML → LaTeX | An `.idml` document and its linked assets | A UTF-8 LaTeX file and an image folder where needed. |
| PDF comparison | Two PDF exports | An HTML comparison report highlighting page differences. |

The converter handles supported headings, lists, footnotes, tables, captions, cross-references and bibliography structures. A shared **style profile** maps LaTeX roles to InDesign paragraph and character styles in both directions.

## Features

- Choose between recognized LaTeX layout settings and the geometry/styles of an InDesign template.
- Select the destination text story in a template with several stories.
- Produce MathType equation graphics as EPS, WMF or GIF, with an optional `.eqp` preferences file.
- Convert embedded MathType equation data back to LaTeX without launching MathType for that extraction.
- Optionally recompose the result using InDesign automation.
- Optionally process TikZ diagrams through XeLaTeX.
- Stop a job or, where available, save a partial result.
- Inspect warnings, detailed equation logs and PDF differences.
- Switch between English and Russian; check for and install application updates.

## Requirements

Use Windows and a writable application folder. Prepare the components required for your workflow:

| Task | Additional requirements |
| --- | --- |
| Create IDML | A complete LaTeX project and an IDML template. Desktop MathType is required when generating equation graphics; `MT6.dll` and IDMLBridge must have matching architectures. |
| Open/edit IDML or recompose automatically | Adobe InDesign; automation must be available for automatic recomposition. |
| Export IDML to LaTeX | The IDML and accessible original linked files. Original author macros and file organization cannot be reconstructed from layout alone. |
| Render TikZ | XeLaTeX on the command path, the required TikZ/preview packages and project dependencies. |
| Compare PDF files | The Win64 application build and a compatible 64-bit `pdfium.dll` next to the EXE. |

A standard conversion without TikZ does not require running XeLaTeX. InDesign recomposition is optional. MathType and Adobe InDesign have their own installation and licensing requirements.

## First LaTeX → IDML conversion

1. Download and extract the complete application archive, then run `IDMLBridge.exe`.
2. Export your InDesign template to `.idml`. For the first test, use a simple visible text frame with recognizable placeholder text.
3. On the left, choose the main `.tex` file, the IDML template, the output folder and a filename without extension.
4. Under **Layout**, choose **InDesign template** for a journal template. Keep separate equation and image folder names, and select the correct template story using **Stories…** if necessary.
5. For a simple first test, leave the optional checkboxes off. Click **Create IDML**.
6. Open the generated IDML in InDesign. Review warnings, linked images, equations and overset text before continuing production work.

The [complete guide](docs/guide.en.md) includes a small LaTeX example, a style-profile example and detailed descriptions of every main-window control.

## First IDML → LaTeX conversion

1. Export the source InDesign document to IDML and make its original equation and image files accessible.
2. On the upper right, choose the IDML file and a separate output folder. Select a style profile if your publication needs one.
3. Click **Create LaTeX project**.
4. Review the generated `.tex`, copied images and equation warnings. Compile the project with your TeX system to compare the result visually.

Keep the generated LaTeX project together with its image folder. Existing `main.tex` files are preserved by selecting a new name for the output.

## Updating

IDMLBridge checks for updates in the background at first launch and then at intervals of at least 24 hours after the previous attempt. **Check for updates** starts a manual check. A newer release changes the button to **Update to v…** and displays release information.

Installation starts when you click the update offer. It waits for current processing and open dialogs, downloads and checks the package, closes the program and restarts the updated version. The updater replaces `IDMLBridge.exe` and also `pdfium.dll` when the library is included in the update archive. Project files, application settings and the selected style profile are retained. See [update instructions](docs/guide.en.md#idml-updates).

## Limitations and review

IDMLBridge supports practical conversion workflows; arbitrary LaTeX classes, custom macros and complex layouts can need manual adjustment. Review reading order, figure placement, fonts, numbering, table overflow and equations. Reverse conversion produces a new LaTeX project rather than the author’s original macro/file structure.

Equation extraction requires retained MathType data. Ordinary scanned equations are not recognized by appearance. PDF comparison uses rendered page images in page order; it does not replace print-production checks or mathematical proofreading.

## Documentation and support

- [English user guide](docs/guide.en.md)
- [Руководство на русском](docs/guide.ru.md)
- [Official product page and download](https://mtscript.ru/documents/item/en/idmlbridge)
- [MT-Script organization](https://github.com/mt-script)
- [MT-Script | Scientific Publishing Tools on YouTube](https://www.youtube.com/@mt-script)

Use the contact details on the website or in **About** for support. Include a small reproducible example and relevant log entries after removing confidential content.

IDMLBridge is an independent product of **mt-script**. MathType and Adobe InDesign are separate products. See [NOTICE.md](NOTICE.md) for rights and trademark information.
