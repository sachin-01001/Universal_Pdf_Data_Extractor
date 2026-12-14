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
