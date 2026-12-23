# Zoning Data QA and Extraction Tool

**From a single checking script to a Windows desktop application for zoning GIS data.**

**Author:** Muneeb Ul Hassan · **Domain:** GIS, urban planning data, automation · **Platform:** Windows desktop

### ▶ [Open the interactive screen tour](https://hassanarshed6-alt.github.io/GIS-Portfolio/QA_Zoning_App/)

> A project showcase. The production source code and rules are not published. Built with the help of AI coding assistants (Codex and Claude).

---

## Summary
Zoning rules sit in long ordinance documents and zoning maps sit in shapefiles. Both must become consistent tables: **Zone Type**, **Permitted Land Use (PLU)** and **Controls** (development standards). This tool sets up, extracts, cleans and checks that data.

## How the project grew

```mermaid
flowchart TD
    S1[1. QA checking code] --> S2[2. Smarter PLU duplicate detection]
    S2 --> S3[3. Desktop app and installer]
    S3 --> S4[4. Maps: drag and drop a SHP]
    S4 --> S5[5. Ordinance reading and PDF to Word]
    S5 --> S6[6. New city setup and data extraction]
    S6 --> S7[7. AI providers and reusable rules layer]
```

### 1. Quality checking code
A Python engine (first run through a Streamlit interface) checked the prepared data: file and PDF naming, zone codes against the map, land use keys, the Controls file and Zone Type files, with a Word report of the results.

### 2. PLU duplicate and similarity check
**Challenge:** the same use can be written in slightly different ways, while uses that look alike can mean different things (for example "with" and "without").
**Solution:** fuzzy text matching with a similarity score and row numbers, spell checking, built-in rules to leave out clearly different uses, and an optional AI helper to judge doubtful pairs. A companion screen cleans up formatting and lets the user review every change.

### 3. Desktop application
The checks became a Windows app with its own window, a sidebar with issue counts, and a one-file installer so colleagues can use it without setting up Python. A system check explains missing requirements in plain words.

### 4. Shapefile maps
Drag and drop (or browse for) a zipped shapefile to see its zoning districts on a map straight away. It can also export the list of unique zones.

### 5. Ordinance reading and PDF to Word
The app reads ordinance PDFs, using OCR for scanned pages, and converts them to Word. It can also help find an ordinance online.

### 6. New city setup and data extraction
- **Start a new city:** creates folders and prepares zone codes, names and map date from the shapefile.
- **Extract data:** reads the ordinance, asks about anything uncertain, then fills Zone Type, PLU and Controls.
- **Safety:** files are backed up first, readings are saved, and can be reset for one city or all.
- **Feedback:** a progress bar shows the current step and time.

### 7. AI providers and rules layer
Optional Groq, Google Gemini and OpenRouter keys, with key testing, usage limits and automatic fallback. Without a key, built-in rules are used. Classification rules learned from completed work are kept in a replaceable layer, so they can improve without rebuilding the app.

## Reader improvements made in V15
| Problem found in testing | Change made |
|---|---|
| District purpose text was missed | Copied from the ordinance's own purpose section |
| Conditional-use table columns were skipped | Permitted and conditional columns are both read |
| References to other sections were not followed | Referenced sections and districts are opened |
| Uses were guessed from district names | Uses not written in the ordinance are removed and listed |
| Development standards came out thin | Condition details captured and a second, closer read added |

## Application walkthrough

Screenshots of the desktop application.

### 1. Start a new city
![Start a new city](screenshots/01_start_new_city.png)

The analyst types the city, county and state, then drops in the zipped shapefile and, optionally, the ordinance PDF. The app previews the folder and file names it will create (here for Pearsall, Texas), confirms the shapefile was found, and can also convert the PDF to Word.

### 2. Shapefile map
![Shapefile map](screenshots/02_shp_map.png)

A zipped shapefile dropped into Quick view is mapped without adding anything to the city folders. Clicking a district shows its zone code, zone name and geometry type. The same screen exports the list of unique zones.

### 3. Extract data
![Extract data](screenshots/03_extract_data.png)

The app reads the ordinance for the chosen city with a live progress bar through five stages: read the PDF, Zone Type, PLU, Controls and final checks. City files are not changed until the analyst chooses to add the data.

### 4. QA results
![QA results](screenshots/04_qa_results.png)

One run summarises passed checks, warnings and errors: folder structure, file and PDF names, zone codes and duplicates. Here 21 checks pass and 1 error is flagged, a zone on the map that is missing from the PLU files. Sidebar badges show where to look.

### 5. AI usage and system check
![AI usage and system check](screenshots/05_ai_usage_system_check.png)

Requests and tokens are tracked for Groq, Google Gemini and OpenRouter, with per-minute and per-day limits. The system check below confirms the components the app needs are installed.

## Architecture
```mermaid
flowchart LR
    UI[App window] --> API[Local server on this computer]
    API --> QA[QA engine]
    API --> NEW[New city]
    API --> EXT[Extraction]
    API --> MAP[Map view]
    API --> PDF[PDF to Word]
    EXT --> AI[Optional AI providers]
    EXT --> R[Rules layer]
```
Features are separate add-ons, so a failure in one does not stop the others.

## Skills demonstrated
- **GIS:** shapefile processing, zoning classification, map visualisation, data quality assurance
- **Python:** GeoPandas, Shapely, Folium, pandas, RapidFuzz, PyMuPDF, pdfplumber, RapidOCR, python-docx
- **Software delivery:** local web interface, pywebview, PyInstaller, Inno Setup, versioned releases
- **Product work:** turning a manual team process into a tool, gathering fixes from real use, iterating over 15 versions
