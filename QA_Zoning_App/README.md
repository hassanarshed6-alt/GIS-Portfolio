# QA Zoning App: Zoning Data QA and Extraction Tool

A Windows desktop application that helps turn municipal zoning ordinances and shapefiles into structured, quality-checked GIS data.

> This is a showcase of the project. Source code, installers, rules and project data are not published.

## The problem
Zoning rules live in long PDF ordinances, while the maps live in shapefiles. Turning both into consistent tables by hand is slow and error-prone.

## How it works

```mermaid
flowchart LR
    A[Zoning shapefile] --> B[Set up a new city]
    C[Ordinance PDF or web page] --> D[Read the ordinance]
    B --> D
    D --> E[Analyst answers open questions]
    E --> F[Zone Type, Use and Controls tables]
    F --> G[Quality checks]
    G --> H[Word report]
```

## Features

| Feature | What it does |
|---|---|
| New city setup | Reads a zipped shapefile and prepares zone codes, names, map date and folders |
| Ordinance reader | Reads PDFs, with OCR for scanned pages, and proposes zone types, permitted uses and development standards |
| Human review | Asks about anything uncertain before writing data |
| Safe writing | Backs up files before changing them |
| Quality checks | Validates the prepared data and produces a Word report |
| Map view | Shows zoning districts, including a quick view straight from a zip file |
| PDF to Word | Converts ordinances, using OCR when the file is a scan |
| AI assistance | Optional AI providers with automatic fallback and usage display |
| System check | Tests what the app needs and explains fixes in plain words |

## Design approach
- Fixed rules combined with optional AI assistance
- Separate add-ons, so one failing part does not stop the others
- A person reviews uncertain results before data is written

## Tools
`Python` · `GeoPandas` · `Shapely` · `Folium` · `PyMuPDF` · `pdfplumber` · `RapidOCR` · `pywebview` · `PyInstaller`
