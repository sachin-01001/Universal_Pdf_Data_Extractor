# Universal_Pdf_Data_Extractor
eb app (ready for GitHub Pages) to extract book metadata—Title, Author, ISBN, Binding, Publisher, and Weight—from multi-format PDFs into Excel (.xlsx) using Gemini AI and a self-learning local pattern memory.
A lightweight, serverless single-page web application designed to be hosted directly on GitHub Pages. It extracts structured book metadata from PDFs that arrive in varying layouts—such as catalogs, invoices, or packing slips—and exports the results into an Excel (.xlsx) spreadsheet.

Key Features
GitHub Pages Ready (index.html): Runs completely in the browser with no backend server or build step required.

Target Metadata Extraction: Extracts Title, Author, ISBN, Binding, Publisher, and Weight from uploaded PDFs.

AI-Assisted Extraction: Uses Gemini AI structured JSON output to analyze and understand unstructured or shifting PDF formats.

Self-Learning Pattern Memory: Lets you select text/labels in the raw text inspector to save format rules locally (localStorage) and export/import learned rules as JSON.

Excel Export: Generates a downloadable .xlsx workbook containing both the extracted book records and learned rules.

Tech Stack
HTML, CSS & JavaScript (single-file web app)

PDF.js for client-side PDF text extraction

SheetJS (xlsx) for Excel workbook generation

Gemini API for AI-powered PDF analysis and extraction
# Universal Book Catalog & Amazon Enrichment Studio (v3)

## What's New in v3 (Power / Internet Drop & Resume Support)
- **Server Checkpoint (`progress_checkpoint.json`)**: Every completed ISBN, PDF book, or link-harvested book is saved atomically right away so power cuts or internet drops do not wipe prior progress.
- **Browser Auto-Backup (`localStorage`)**: Extracted table rows are automatically backed up in your browser.
- **Resume From Checkpoint Button**: Click **Resume From Checkpoint** after power or internet returns to skip already-saved items and continue from where it stopped.
- **Reset All & Checkpoint**: Clears table rows and deletes `progress_checkpoint.json` when starting a fresh batch.





