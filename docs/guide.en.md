# IDMLBridge — user guide

Documented version: **0.2.21.0**. [Repository home](../README.md) · [Русский](guide.ru.md).

The instructions refer to controls by their displayed names. Open the image separately to view it at its full size.

## Contents

- [Where to start](#idml-section-1)
- [First launch and interface language](#idml-section-2)
- [From LaTeX to IDML](#idml-section-3)
- [Equations, images and the target story](#idml-section-4)
- [Optional settings and conversion](#idml-section-5)
- [Example of laying out a journal article](#idml-section-6)
- [From an InDesign layout to a LaTeX project](#idml-section-7)
- [Checking the exported LaTeX project](#idml-section-8)
- [Monitoring, finishing and stopping a job](#idml-section-9)
- [Mapping LaTeX and InDesign styles](#idml-section-10)
- [Comparing two PDF versions](#idml-section-11)
- [Automatic update checks and installing an update](#idml-updates)
- [Troubleshooting](#idml-section-12)

<a name="idmlbridge"></a>

<a name="idmlbridge-download"></a>

[Download ↓](https://mtscript.ru/documents/item/en/idmlbridge#idmlbridge-download)

**IDMLBridge is free to download and use.**

IDMLBridge converts a LaTeX manuscript into an Adobe InDesign document and turns a finished layout into an editable LaTeX project. It uses **IDML**, an interchange format that InDesign can open and export.

<a name="idml-window"></a>

![IDMLBridge: main window in English](images/idmlbridge-en.png)

<a name="idml-section-1"></a>

## Where to start

If the author sent you a project with `.tex` files, use the **left side** of the window. To turn an existing publication into LaTeX, fill in the **upper-right panel**. Both directions share the style profile [Style profile for both directions](#idml-control-26).

The paths in the screenshots are examples. Click **Browse…** to the right of a field to select a file or folder, or paste the path directly into the field.

See [Updates](#idml-updates) for automatic checks and installing a newer version.

<a name="idml-section-2"></a>

## First launch and interface language

Extract the entire archive to a Windows folder you can write to, such as `D:\Tools\IDMLBridge`. Run `IDMLBridge.exe`. English is the default on first launch. If the interface is in Russian, select **English** from the **Язык (Language) [Language](#idml-control-15)** list in the upper-right corner.

### What you need

| Task | What to prepare |
| --- | --- |
| **Create IDML** | The main .tex file, all referenced files and an .idml template. The template is required in both layout modes. To render equations as graphics, install MathType. Its MT6.dll must match the architecture of IDMLBridge (32-bit or 64-bit). |
| **Create LaTeX** | The source .idml file and its linked files. IDMLBridge can extract embedded MathType equation data without launching MathType. |
| **Optional operations** | [Recompose in InDesign](#idml-control-12) requires an InDesign installation that supports automation. [TikZ via XeLaTeX](#idml-control-13) requires XeLaTeX. PDF comparison [Compare PDFs…](#idml-control-27) requires the Win64 build and a compatible pdfium.dll. |

IDMLBridge recognizes headings, lists, footnotes, tables, captions, references and bibliographies. If the author uses a custom class or macros, compare the result with the author’s PDF. Pay particular attention to numbering and equations.

<a name="idml-section-3"></a>

## From LaTeX to IDML

<a name="idml-control-1"></a>

### Layout

**LaTeX layout** is a good starting point if you want to retain the appearance of the author’s manuscript. IDMLBridge uses the page size, margins, columns, fonts and spacing it can identify. If it cannot safely adjust the frames, it keeps the template geometry and logs a warning. It handles text formatting separately.

Choose **InDesign template** to match the other articles in a journal. This option preserves the template’s geometry and styles. Both modes require a template file in [InDesign template](#idml-control-3).

<a name="idml-control-2"></a>

### Main LaTeX file

Select the root file, usually `main.tex`, that contains `\documentclass` and `\begin{document}`. Keep the relative locations of files loaded with `\input` or `\include`, graphics and bibliography files intact. If you select a single chapter, the output will omit the rest of the manuscript.

<a name="idml-control-3"></a>

### InDesign template

Open the journal layout in InDesign and export a copy as IDML. Leave a short sample in the main text frame, such as “Insert article here”. This makes the target story easy to identify in [Template story and the Stories… button](#idml-control-9). Export INDD and INDT files to IDML first.

<a name="idml-control-4"></a>

### IDML output folder

Choose a separate folder, such as `D:\Article\Layout`. If you enter a path manually, IDMLBridge will try to create any missing folders. Allow enough space for the document, equations and copies of the graphics.

<a name="idml-control-5"></a>

### File name without extension

Enter `article` without a path. The output file will be `article.idml`. You must confirm before replacing an existing file. To keep both versions, enter `article_v2`. The output file and the source template must have different paths.

<a name="idml-section-4"></a>

## Equations, images and the target story

<a name="idml-control-6"></a>

### Equation folder

Keep `Equations` or enter another short folder name. Each equation gets its own file, such as `Eqn00001.eps`. If the number is already in use, IDMLBridge finds the next available one.

<a name="idml-control-7"></a>

### Image folder

By default, IDMLBridge stores copies of the graphics in `Images`. Enter **different subfolder names without paths** in [Equation folder](#idml-control-6) and [Image folder](#idml-control-7). Both folders sit alongside the IDML file. Moving the document alone can break the links in InDesign.

<a name="idml-control-8"></a>

### Equation format

| Format | When to use it |
| --- | --- |
| **EPS** | The default. Choose EPS for vector equations in a production workflow that accepts EPS files. |
| **WMF** | Choose WMF if your Windows layout workflow already uses Windows Metafiles. |
| **GIF** | A raster format. Check that thin lines, subscripts and superscripts remain sharp at their final size, especially after enlargement. |

<a name="idml-control-9"></a>

### Template story and the Stories… button

A story is a continuous flow of text in one frame or a series of threaded frames. In the output document, IDMLBridge **replaces the entire contents of the selected story**. If the template has only one visible story, leave this field blank. You do not need to type “Auto”.

If there are several stories, click Stories… and check the opening text and frame count. Select the row containing the sample from [InDesign template](#idml-control-3). You can also enter the exact Self ID, such as `u123`, or a path such as `Stories/Story_u123.xml`. These values depend on the template. Changing the template clears the selection.

Some complex stories may be unavailable for replacement. A hidden story remains hidden if you select it manually. For your first test, use a simple, visible text frame.

<a name="idml-control-10"></a>

### MathType preferences

If your publisher provides a MathType preferences file (`.eqp`), select it here. For a basic test, leave the field blank. Check the size and typeface of one equation before converting a long chapter.

<a name="idml-section-5"></a>

## Optional settings and conversion

All three checkboxes are clear on first launch. Select only the options you need. A standard conversion without TikZ diagrams does not require XeLaTeX.

<a name="idml-control-11"></a>

### Detailed equation log

Select this option if an equation looks different or you need to check a complex expression. IDMLBridge compares the original LaTeX with the code it recovers from the equation and records differences in the log [Open log](#idml-control-21). Different code can represent the same mathematics, so compare the rendered expressions visually. A difference alone does not prevent equation creation.

<a name="idml-control-12"></a>

### Recompose in InDesign

Use this option to prepare a paginated layout. Close any open InDesign dialogs first. IDMLBridge may start InDesign, open a temporary copy, add pages and threaded frames, check tables and update page references.

With this option clear, IDMLBridge creates the IDML file independently. If automation is unavailable, it may save the document without recomposing it and log a warning. In either case, open the result and check for overset text, overflowing table cells, missing fonts and incorrect page numbers.

<a name="idml-control-13"></a>

### TikZ via XeLaTeX

For diagrams in a `tikzpicture` environment, install XeLaTeX, the `tikz` and `preview` packages and the other packages your project requires. Check that you can run `xelatex` from a command prompt. IDMLBridge processes each diagram separately and places it as a PDF if rendering succeeds.

Allow code to run only for projects you trust. Clicking No cancels the run. To proceed without executing project code, clear [TikZ via XeLaTeX](#idml-control-13) and click [Create IDML](#idml-control-14) again. If rendering fails, check the log and the diagram source retained in the document.

<a name="idml-control-14"></a>

### Create IDML

Review [settings in the left side of the window](#idml-section-3) and the shared style profile [Style profile for both directions](#idml-control-26). Click the button once. Wait for the job to finish before using MathType manually. Follow the log [Log](#idml-control-19) and status [Status and progress bar](#idml-control-23). Once the file is saved, click [Output folder](#idml-control-22) and look for the name you entered in [File name without extension](#idml-control-5).

<a name="idml-section-6"></a>

## Example of laying out a journal article

Suppose the author has sent you `D:\Article\Source` with a manuscript, `main.tex`, and a graph, `plot.pdf`. Your journal template is `D:\Article\journal.idml`. You want the article to follow the journal’s house style.

### Prepare a short sample

Save the following text as `main.tex` in UTF-8. Place a single-page graphic named `plot.pdf` in the same folder. If you have no graphic, omit the line with `\includegraphics`.

```latex
\documentclass{article}
\usepackage{graphicx}
\begin{document}
\section{Results}
The energy is $E=mc^2$.
\includegraphics[width=6cm]{plot.pdf}
\end{document}
```

### Convert the sample

1. Select InDesign template in [Layout](#idml-control-1). Open `main.tex` in [Main LaTeX file](#idml-control-2) and `journal.idml` in [InDesign template](#idml-control-3). Set [IDML output folder](#idml-control-4) to `D:\Article\Layout` and enter `article` in [File name without extension](#idml-control-5).

2. Keep `Equations`, `Images` and `EPS` in [Equation folder](#idml-control-6), [Image folder](#idml-control-7) and [Equation format](#idml-control-8). In [Template story and the Stories… button](#idml-control-9), identify the main story by its sample text. You can clear [MathType preferences](#idml-control-10) and [Style profile for both directions](#idml-control-26) to test the built-in settings.

3. Clear [Detailed equation log](#idml-control-11), [Recompose in InDesign](#idml-control-12) and [TikZ via XeLaTeX](#idml-control-13) and click Create IDML [Create IDML](#idml-control-14). When the job finishes, check Issues [Issues and All entries](#idml-control-20) and click Output folder [Output folder](#idml-control-22).

### Check the result

| What to open | What to expect after a successful conversion |
| --- | --- |
| **article.idml** | The selected story should contain the Results heading, a paragraph with the equation and the graph. Check that the running headers and footers are intact and that the text fits the frame. |
| **Equations** | If the folder was empty, look for Eqn00001.eps. Check the superscript 2 and the equation’s position relative to the text baseline. |
| **Images** | Find the copy of plot.pdf and check its link in InDesign. Send both subfolders along with the layout file. |

To compare the two layout modes, enter `article_tex` in [File name without extension](#idml-control-5), select LaTeX layout in [Layout](#idml-control-1) and run the conversion again. Compare the width of the text area and the spacing in both versions.

<a name="idml-section-7"></a>

## From an InDesign layout to a LaTeX project

<a name="idml-control-15"></a>

### Language

When no job is running, select English or Русский (Russian). The choice changes labels, tooltips and dialogs. Your publication stays in its original language. Some technical log messages remain in their original language as well.

<a name="idml-control-16"></a>

### Source InDesign document

Select an `.idml` file. If you have an `.indd` file, open it in InDesign, relink any missing files and export it as IDML. Keep the original images and equation files accessible. You can ignore the [settings in the left side of the window](#idml-section-3) when exporting to LaTeX.

<a name="idml-control-17"></a>

### LaTeX project folder

Choose a separate folder. IDMLBridge creates `main.tex` in UTF-8 and, if needed, an `Images` subfolder. If `main.tex` already exists, it stays intact. Subsequent exports use `main-2.tex`, `main-3.tex` and so on.

<a name="idml-control-18"></a>

### Create LaTeX project

1. To test the reverse conversion, select `D:\Article\Layout\article.idml` from the previous example in [Source InDesign document](#idml-control-16). Set [LaTeX project folder](#idml-control-17) to `D:\Article\Back`. Select a style profile in [Style profile for both directions](#idml-control-26) if needed.

2. Click [Create LaTeX project](#idml-control-18), wait for the job to finish and click [Output folder](#idml-control-22). Open the saved TeX file and look for the Results heading, the expression with the exponent and the reference to the graph in `Images`.

3. Open a command prompt in the project folder. If XeLaTeX is installed, run `xelatex main.tex`. Substitute the actual file name if it differs. Compile again to update references. The TeX system creates the PDF.

<a name="idml-section-8"></a>

## Checking the exported LaTeX project

Open the new file in a LaTeX editor. IDMLBridge reconstructs the project from the layout. IDML does not record how the author split the manuscript into files or which custom macros they originally used.

### Check the text

1. Compare headings, paragraphs, lists, footnotes, tables and captions with the original. IDMLBridge exports the whole threaded story, including any overset text that did not fit into the final InDesign frame.

2. Check the reading order of independent frames, sidebars and illustrations. In a complex layout, the position of each figure relative to the nearest paragraph is an estimate. Check the visibility of layers and conditional text in the source document.

3. If a heading becomes body text, search the log [Open log](#idml-control-21) for `Unmapped paragraph style`. Correct the mapping in [Style profile for both directions](#idml-control-26) and export again to a new folder.

### Distinguish an equation from a picture

IDMLBridge extracts MathType data in **MTEF** format from a graphic and converts it into LaTeX commands. A scan or screenshot of an equation contains only pixels. IDMLBridge cannot reconstruct the formula from those pixels.

Keep original names such as `Eqn0001.wmf` or `Eqn00001.eps`. IDMLBridge may still find MTEF data in renamed WMF and GIF files. For EPS files, it is especially important to retain the `Eqn` prefix followed by four or five digits.

| What to look for | What to do |
| --- | --- |
| **MathType -&gt; LaTeX** | Check the log totals for Всего (total), Преобразовано (converted), Требуют проверки (need review) and Не прочитано (could not be read). |
| **LATEX\_PARTIAL** | Part of the expression needs review. Compare the original in Images with the LaTeX code and the compiled PDF. Check fractions, subscripts, superscripts, brackets and Greek letters. |
| **\[ERROR MathType …\]** | Locate the named file and restore its link. If the original was available, inspect the saved copy. If the equation data is missing, you may have to retype the equation. |

### Check the graphics

Open `Images`. For PDF, PNG and JPEG, the project can use copies of the original files. For other formats, IDMLBridge creates a PNG preview when possible. If you see `[Graphic: …]` in the text, find the original file name and the `Optional PDF preview` entry in the log. If needed, create a PDF with the specified name and recompile.

<a name="idml-section-9"></a>

## Monitoring, finishing and stopping a job

<a name="idml-control-19"></a>

### Log

This panel shows recent operations and the saved file path. It holds a limited number of entries. Note the name of any problem equation or graphic before starting another job. Use [Open log](#idml-control-21) to see earlier entries.

<a name="idml-control-20"></a>

### Issues and All entries

When the job ends, click Issues to see up to 1,000 warnings and errors from that job. Click All entries to return to the normal view. The button is disabled if there are no issues.

<a name="idml-control-21"></a>

### Open log

Opens `IDMLBridge.log`, stored in the same folder as the application. Find the latest run and its first `ERROR` or `WARN` entry. When the log reaches about 100 MiB, IDMLBridge moves the previous log to `IDMLBridge.bak`.

<a name="idml-control-22"></a>

### Output folder

Opens the folder containing the saved file in File Explorer. After PDF comparison, the button reads Report folder. It stays disabled if there was nothing to save.

<a name="idml-control-23"></a>

### Status and progress bar

A moving bar means the job is running. The log entry count does not indicate a percentage. “Saved with errors” means a file was created and you need to review its contents using [Issues and All entries](#idml-control-20).

<a name="idml-control-24"></a>

### Stop and save

IDMLBridge stops at the next safe point and saves the completed portion, if possible, as `article_partial.idml` or `main_partial.tex`. If the name is taken, it adds a suffix such as `-2`. Some equations may remain as code. This command is unavailable during PDF comparison.

<a name="idml-control-25"></a>

### Stop or Esc

Cancels the job without saving its output. You can also use it to cancel a request made with [Stop and save](#idml-control-24) before the final write begins. Once the buttons are disabled, wait for the write to finish. You cannot close the window while a job is running.

<a name="idml-section-10"></a>

## Mapping LaTeX and InDesign styles

<a name="idml-control-26"></a>

### Style profile for both directions

The profile tells IDMLBridge which template style represents a section, caption, quotation or emphasis. Clear the field to use the built-in rules. On first launch, IDMLBridge automatically selects `styles.ini` if it is alongside the executable.

For a specific journal, copy `styles.ini` to `journal.ini`, keep the UTF-8 encoding and click Browse… [Style profile for both directions](#idml-control-26) to select the copy. Edit the entries under the appropriate section headings. Keep the application settings file `IDMLBridge.ini` separate from this profile.

### Example of heading and body styles

```ini
[Paragraph]
section=Headings::Section|Heading 1|Section Heading
body=::main_text|main_text|Article Text|Body
[Character]
i=Italic|Emphasis
bi=Bold Italic|Bold Emphasis
```

For `\section{Results}`, IDMLBridge looks for Section in the Headings group first. It then tries Heading 1 and Section Heading, in that order. When exporting to LaTeX, it recognizes all three alternatives. Assign each style to just one role.

Names are case-sensitive. The prefix `::` specifies the root, `Group::Name` specifies a group and `@` precedes an exact Self ID. An unqualified name must be unique. The body text style is `main_text`. If it is missing, IDMLBridge creates it from a suitable base style. Other new styles may have an `LTID` prefix.

### Other profile settings

| Section | What it controls |
| --- | --- |
| **Character and Faces** | The keys b, i, u and t stand for bold, italic, underline and monospaced text. In Faces, specify font styles for b, i and bi, such as Bold, Italic and Bold Italic. |
| **Generated** | CodeFont and CodeFace set the family and face of new code styles. UpgradeLegacyStyles=1 creates updated versions of unmodified styles generated by earlier releases. Set it to 0 to reuse the old definitions. |
| **Options** | Numbering=Source writes heading and caption numbers as text. Numbering=Template lets suitable template styles supply the numbers. Verify cross-references. MatchPureCharacterStyles=1 allows a unique matching character style with no extra formatting. |

<a name="idml-section-11"></a>

## Comparing two PDF versions

<a name="idml-control-27"></a>

### Compare PDFs…

Use this command to compare an approved proof with a revised PDF. IDMLBridge compares pages in sequence. Export both documents with the same page dimensions and cropping settings first.

Run the **64-bit build of IDMLBridge**. A compatible 64-bit `pdfium.dll` must be in the same folder as the executable. Choose two different PDF files without password protection, each up to 256 MiB and between 1 and 5,000 pages long.

### Example of checking a proof

1. Click [Compare PDFs…](#idml-control-27). Choose the approved `Proof.pdf` first, then the revised `Layout.pdf`. The order determines which changes the report identifies as removals or additions.

2. When the comparison finishes, click Report folder [Output folder](#idml-control-22). In the folder containing the **second PDF**, find the file whose name begins with `IDMLBridge-Compare-` and ends in `.html`. Open it in a browser.

3. The report is in Russian. Click “К итогу” (Go to summary) and check the page and difference counts. Clear “Только отличающиеся страницы” (Show only pages with differences) to include identical pages.

4. If you corrected an exponent on page 3, find that page, zoom in on the changed area and check the digit against the correction. Check whether any lines below the equation have shifted.

### Reading the report

The first 40 differing page pairs include thumbnails and a difference map. Darker areas on the map contain more differences. On the enlarged mask, red marks significant changes and yellow marks slight changes. A change of 16 or more levels in any RGB channel counts as significant.

If every page pair differs after you insert a page, check the sequence first. The comparison uses the on-screen rendering at up to 144 dpi. It does not check printing plates, the UserUnit setting or objects outside the CropBox. Warnings about detected differences are expected.

<a name="idml-control-28"></a>

### About

Shows the developer’s name, phone number, email address and website. Click the web address to open it in your browser. Click Close to dismiss the dialog. The button is labeled About in both languages.

<a name="idml-updates"></a>

## Automatic update checks and installing an update

<a name="idml-control-29"></a>

### Check for updates

The update panel is at the bottom of the main window. On first launch, IDMLBridge checks for a newer version in the background. Subsequent automatic checks run no more often than once every 24 hours after the previous attempt; this time is remembered between launches. Checking does not require you to stop a conversion.

**Checks are automatic; you choose when to install.** If a newer release is found, the button changes to **“Update to v…”**. Its publication date and release notes appear in the selected interface language. The download and installation do not start until you click that button. An offer already found can also appear the next time you launch the program.

### How to check and update manually

1. Click **“Check for updates”** [Check for updates](#idml-control-29) to check at any time, without waiting for the 24-hour interval. While the request is running, the button reads “Checking for updates…” and is temporarily disabled.

2. If no newer release is available, the status reads **“Your version is up to date. No updates available.”** Otherwise, review the version number, publication date and release notes.

3. Click **“Update to v…”**. With this label, the button starts an update rather than merely checking again. IDMLBridge saves the current settings before continuing. If saving fails, it reports the error and lets you continue without saving or cancel.

4. If a conversion or PDF comparison is still running, the status reads **“Waiting for the current job to finish…”**. The current job continues, and the normal Stop commands remain available. Close any open application dialogs as well. You cannot start a new job until the update finishes.

5. Once the application is ready, it downloads the archive from the developer’s website. The panel shows the status, percentage and download progress bar. **“Verifying the update…”** is a separate stage that checks the downloaded files after the transfer.

6. After successful verification, the status reads **“Installing update…”**. IDMLBridge closes, replaces its program files and starts again. Wait for the new window and check the version number in its title.

The update replaces `IDMLBridge.exe`. If the archive includes `pdfium.dll`, that library is updated as well. The update archive does not replace your project files, `IDMLBridge.ini` or the selected style profile. The program folder must be writable. The updater keeps the previous executable as `IDMLBridge.old.exe` and includes recovery of the previous version if replacement or startup fails.

### Update messages and the update log

| Message | What to do |
| --- | --- |
| **Check failed. See the log.** | Check your internet connection and try a manual check again later. Details are recorded in the update log. |
| **Release changed. Review the new version.** | The server’s release information has changed since the offer was first shown. The program does not install the revised package without another click: review the updated notes and click “Update to v…” again. |
| **Update failed. See the log.** | Open `IDMLBridge.updates.log` next to the executable. Check write access to the program folder and free disk space. If the error returns, send this log to the developer using the contact details in About [About](#idml-control-28). |

The update log, `IDMLBridge.updates.log`, is separate from the conversion log opened by [Open log](#idml-control-21). The last check time and the available release are stored separately in `IDMLBridge.updates.ini`.

<a name="idml-section-12"></a>

## Troubleshooting

### What to check before trying again

| Symptom | What to check and how to fix it |
| --- | --- |
| **The template contains several stories** | Click Stories… in [Template story and the Stories… button](#idml-control-9) and look for the opening words of the body text. If the entry is unavailable, add a simple text frame without nested objects to a copy of the template and export it as IDML again. |
| **Part of a chapter is missing** | Check the main file [Main LaTeX file](#idml-control-2) and the paths to included files. Search [Open log](#idml-control-21) for the file name following \\input or \\include. Restore the missing file and run the conversion again. |
| **A figure is missing** | Check the path in \\includegraphics and the folders in \\graphicspath. If a graphic is missing, the LaTeX command may remain in the text. For IDML to LaTeX, check the external links in InDesign. |
| **An equation remains as code** | Check that MathType is available, that MT6.dll has the correct architecture and that the path in [MathType preferences](#idml-control-10) is valid. Close any MathType dialogs. Enable [Detailed equation log](#idml-control-11) and test a single equation. Review WARN and ERROR entries, including codes such as \[U+XXXX\]. |
| **The article ends abruptly in InDesign** | Check the text frame for the overset indicator. Thread additional frames, add pages manually or convert again with [Recompose in InDesign](#idml-control-12) selected. Make sure you opened the full file. The suffix \_partial identifies an incomplete export. |
| **A TikZ diagram appears as text** | Check the xelatex command and the project packages. To work with [TikZ via XeLaTeX](#idml-control-13) disabled, place tikz-001.pdf and tikz-001.tex in bridge-assets. The .tex file must contain the exact source of the first diagram block. Increment the number for each subsequent diagram. |

### Where settings are saved

IDMLBridge stores paths, checkbox states, interface language and window size in a file next to the executable, with the same base name and the extension `.ini`. It saves settings when you switch languages, start a job or close the application normally. If it cannot read the settings file at startup, saving is disabled until you restart the application.

To restore the defaults, close IDMLBridge, make a backup and rename `IDMLBridge.ini`. Leave `styles.ini` in place. To contact the developer through [About](#idml-control-28), prepare a short example that reproduces the issue and a log excerpt with any confidential information removed.

[Back to the IDMLBridge download](#idmlbridge-download)

## About this documentation and the application

This guide is published by [mt-script](https://github.com/mt-script). The application is free to download and use. MathType and Adobe InDesign are separate products with their own installation and licensing requirements. See the [rights and trademark notice](../NOTICE.md).

[Website](https://mtscript.ru) · [YouTube](https://www.youtube.com/@mt-script)
