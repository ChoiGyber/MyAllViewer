# MyAllViewer

[한국어](README.md)

A lightweight viewer for images, documents, code, videos, 3D models and medical scans. Preview PDF, Hangul (HWP), Word, Excel and PowerPoint files without any other program, and find any file on your computer by typing its name. Available for Windows, macOS and Linux.

It is [MyImgViewer](https://github.com/ChoiGyber/MyImgViewer) with document previews added. The two apps are installed separately and keep separate settings.

## Features

- **File search**: type a name in the box at the left of the address bar to search the whole computer, or only the drives you pick, instantly.
- **Document previews**: page through and zoom, or type a page number to jump there. The file list shows the first page as a thumbnail.
- **Copy or capture a page**: copy or save one page of a document as an image, including the parts outside the screen. You can also copy just its text.
- **Markdown and code**: Markdown is shown formatted; PHP, JSP, JavaScript, Python and other source code is highlighted. Old Korean text files (CP949) are read correctly.
- **Web pages**: saved HTML and MHT files look as they do in a browser, and a button shows their source. Scripts are not run and nothing is loaded from the internet; use the button to open pages that need them in your browser.
- **Database files**: see the tables of SQLite, exported SQL (`sql`), Access and dBASE files, sort them, and search one table or the whole file. Press `SQL` to see the structure and data as SQL and search there too. Files are only read, never changed, and SQL statements are never run.
- **Bibles**: open the databases of Bible programs and Bible files by book and chapter, and search for words or a place such as `John 3:16`. No Bible text is included, so open the files you have. Encrypted Bibles cannot be opened.
- **Open in an editor**: right-click a file or document and choose Edit to open it in your default program. If that program can only view the file, you can choose from the programs that can edit it.
- **Find in documents**: press `Ctrl+F` (`⌘F` on Mac) to search inside any document that has text: PDF, HWP, Word, Excel and PowerPoint, as well as sheet music, drawings and building models (IFC). Text inside scanned images is not found.
- **Notes**: see, search and copy Windows Sticky Notes, Mac Notes (including iPhone notes synced through iCloud) and Mac Stickies. Open them from Quick access on the left. On a Mac you need to turn on Full Disk Access in System Settings. Pictures and tables are not shown.
- **Android app files**: see the name, icon, version and permissions of an APK without installing it.
- **CAD drawings**: pan and zoom AutoCAD drawings (DWG, DXF), switch layers on and off, and copy the visible part as an image.
- **Sheet music**: see Finale, MuseScore, Guitar Pro, NoteWorthy Composer, MusicXML and ABC scores laid out in pages with lyrics and chords. Copy or save a page as an image, or copy its text.
- **E-books, RTF and mail**: read EPUB books with their contents beside them, pick up where you left off, and search the whole book. Change the text size and line spacing. RTF documents and saved mail (EML) open in the same view. Pictures a mail would load from the internet are blocked.
- **Worship slides**: see ProPresenter 7 and FreeShow themes, slides and playlists without those programs.
- **Files inside archives**: open ZIP, 7z, TAR, ALZip (EGG, ALZ) and comic books (CBZ) like folders without extracting them. Split EGG and ALZ files work when every part is in the same folder. Password-protected archives cannot be opened. The original is never changed, and programs are listed by name only.
- **Font previews**: type your own text to see how a font looks without installing it.
- **3D models**: turn STL, OBJ, FBX, GLB, STEP and other files around and check their size.
- **Building models**: turn IFC (BIM) files around, show or hide storeys, and click a part to see its name and class.
- **Medical scans**: step through CT, MRI and X-ray images (DICOM) and adjust the brightness. `DICOMDIR` and files without an extension on hospital discs open too.
- **Video and audio**: play MP4, MOV, WebM, MKV, MP3, M4A, FLAC and more.
- **View and edit images**: open JPG, PNG, WebP, AVIF, TIFF, GIF, BMP, SVG, HEIC and more; resize, rotate, flip and convert them, one at a time or in batches.
- **Capture**: the full screen, a window or a rectangular area. With several monitors, the one under the mouse cursor is captured.
- **Print**: print whatever you are viewing, including PDF, Hangul, Office, text, web pages, drawings and images. Choose the paper and pages and see a preview first.
- **Korean and English**: starts in the system language; switch with the `EN`/`한` button.

| Document | Files |
|---|---|
| PDF | `pdf`, `ai` (saved with PDF content) |
| Hangul | `hwp`, `hwpx`, `hwt` |
| Samsung Hunminjeongeum | `gul` (saved by version 5.0 or later) |
| InDesign | `indd`, `indt`, `idml` |
| Affinity | `af`, `afdesign`, `afphoto`, `afpub`, `aftemplate` |
| CorelDRAW | `cdr`, `cdt`, `cmx` |
| ArtCraft | `pcraft`, `designcraft`, `figcraft` (the finished picture stored in the file) |
| Jupyter notebook | `ipynb` (code is not run) |
| Word | `docx`, `docm`, `doc` |
| Excel | `xlsx`, `xlsm`, `xls` |
| LibreOffice, OpenOffice | `odt`, `ott`, `ods`, `ots` |
| PowerPoint | `pptx`, `pptm`, `ppsx`, `ppt`, `pps` |
| Text | `md`, `txt`, `log`, `csv` |
| Web pages | `html`, `htm`, `xhtml`, `mht`, `mhtml` |
| Code | `php`, `jsp`, `asp`, `css`, `js`, `ts`, `vue`, `py`, `java`, `cs`, `json`, `xml`, `yaml` and more |
| Databases | `db`, `sqlite`, `sqlite3`, `db3` (SQLite), `sql`, `mdb`, `accdb`, `dbf` |
| Bibles | `bdb`, `sdb`, `cdb`, `mybible`, `bblx`, `bbli`, `btx`, `usfm`, `sfm`, `rvbible`, `proref`, and `db`, `mdb`, `xml`, `json`, `csv`, `txt` files that hold a Bible |
| Sticky Notes, Mac Notes | `snt`, `plum.sqlite`, `NoteStore.sqlite` |
| CAD drawings | `dwg`, `dxf`, `dwt` |
| Sheet music | `musx`, `mus`, `mscz`, `mscx`, `gp`, `gpx`, `gp3`, `gp4`, `gp5`, `nwc`, `nwctxt`, `musicxml`, `mxl`, `abc` |
| E-books | `epub` (not books locked by DRM) |
| Mail and rich text | `eml`, `rtf` |
| Worship slides | `protheme`, `pro`, `probundle`, `proplaylist` (ProPresenter 7), `show`, `project`, `fsproject`, `fstemplate`, `fstheme` (FreeShow) |
| Archives | `zip`, `cbz`, `7z`, `tar`, `tar.gz` (`tgz`), `tar.bz2` (`tbz2`, `tbz`), `tar.xz` (`txz`), `gz`, `bz2`, `xz`, `egg`, `alz`, `rar`, `cbr`, `lzh`(`lha`), `cab`, `iso`, `jar`, `war`, `cb7`, `cbt`, `zst`(`tzst`), `lz`(`tlz`), `z`(`taz`), `cpio`, `ar` |
| Camera raw | `arw` `cr2` `cr3` `crw` `nef` `nrw` `dng` `orf` `raf` `rw2` `pef` `srw` and more, 23 in all (the picture the camera stored in the file) |
| Android app details | `apk` |
| Fonts | `ttf`, `otf`, `woff`, `woff2` |
| Building models | `ifc` |
| 3D | `stl`, `obj`, `fbx`, `glb`, `gltf`, `ply`, `3mf`, `dae`, `3ds`, `step`, `iges` |
| Medical scans | `dcm`, `DICOMDIR`, DICOM files without an extension |

Documents open read-only and never leave your computer. Macros and scripts are not run.

### File search

- Several words, as in `report 2026`, find names that contain all of them. Use `*` and `?`, as in `*.pdf` or `IMG_????.jpg`, or include a folder, as in `Photos\Trip`.
- The list of files is read once. **Only file names and locations** are stored, in the app's data folder on your computer. File contents are never read or sent anywhere. **Delete list** removes everything that was stored.
- On Windows, granting administrator permission once lets the app read the file list straight from the disk, which is faster. After that, changes are followed without it. Search also works if you decline.
- macOS may ask for access to your folders. The `Library` folder, where apps keep their data, is not searched, except for cloud files such as iCloud Drive.
- On Linux the list is read again every five minutes while you search.
- Point at a result to get buttons beside its name: copy path, show in Explorer (or folder), and open with the default app. The right-click menu can also copy the folder path. Files that can run are never opened.

### Good to know

- Line breaks and fonts can differ slightly from the original program. A similar font is used when a document's font is not installed.
- Password-protected documents and documents from Word 95, PowerPoint 95 or earlier cannot be previewed. **Open in default app** opens them in the program you have installed.
- Older formats (`doc`, `xls`, `ppt`) are converted for viewing, so they can look slightly different. The original file is not changed.
- **Medical scans are for reference only, not for diagnosis.** Patient names and IDs are hidden by default and never included in captures. Scans stored as 12-bit JPEG cannot be opened.
- Videos play if your system supports the format. On Windows, HEVC videos from iPhones need the paid [HEVC Video Extensions](https://apps.microsoft.com/detail/9NMZLZ57R3T7) from the Microsoft Store. Files that cannot be played can be opened in your default app.
- Images from the internet inside Markdown files are not loaded.
- Excel files show stored results. A formula cell without a stored result looks empty.

## Shortcuts

On macOS you can use `⌘` instead of `Ctrl`.

| Key | Images | Documents |
|---|---|---|
| `←` `→` | Previous / next image | Previous / next page |
| `↑` `↓` · `PageUp` `PageDown` | Previous / next image | Scroll |
| `Home` `End` | | First / last page |
| `+` `-` `0` | Zoom in / out / reset | Zoom in / out / fit |
| `Ctrl+C` | | Copy the current page as an image |
| `Ctrl+Enter` · `Ctrl+Shift+C` | Search results: show in folder / copy path | Search results: show in folder / copy path |
| `Esc` | Back to the list | Back to the list |
| `Ctrl+F` | Search files | Find in the document |
| `Ctrl+Shift+F` | Search files | Search files |
| `Ctrl+L` | Type an address | Type an address |
| `F3` · `Ctrl+G` | | Go to the next match (`Shift+F3` for the previous one) |
| `Ctrl+O` | Open a file | Open a file |
| `F5` | Reload | Reload |
| `Ctrl+P` | Print | |
| `Ctrl+Z` · `Ctrl+Y` | Undo / redo | |
| `Delete` | Move to trash | |

## Download

Get it from the [home page](https://gyberstudio.com/products/myallviewer/) or from the [Releases](https://github.com/ChoiGyber/MyAllViewer/releases/latest) of this repository. The installed app tells you when there is a new version.

## Report a problem

This repository takes problem reports and hosts the installers. The source code is not public. Please write problems and wishes in [Issues](https://github.com/ChoiGyber/MyAllViewer/issues).

The **Report a problem** button opens a new issue with the app version and operating system filled in. Please [report security vulnerabilities privately](SECURITY.md). See the [privacy policy](PRIVACY.en.md) for what the app does with information.

## License

Free to use, including at work in companies. Selling or redistributing the app or its source code requires permission. This applies from 1.13.0; see [LICENSE](LICENSE) for details. Licenses of bundled third-party modules are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The material needed to rebuild the app with a modified version of the LGPL libraries (occt-import-js, Open CASCADE) is available on request. Contact: customer@gyberstudio.com
